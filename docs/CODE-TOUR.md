# Solo Loan: code tour

This page walks through the source code for people who want to read it themselves. It helps if you have seen some Rust
and know that a Solana program gets a list of accounts and some bytes. The rules behind the code are in the
[design](../DESIGN-V2.md).

- [Three files](#three-files)
- [How a call runs](#how-a-call-runs)
- [The record of a loan](#the-record-of-a-loan)
- [The seven actions](#the-seven-actions)
- [How funds move](#how-funds-move)
- [Which accounts are checked](#which-accounts-are-checked)
- [Why it looks like this](#why-it-looks-like-this)
- [Questions to ask while reading](#questions-to-ask-while-reading)

## Three files

| File | Lines | What it does | Knows Solana? |
| --- | --- | --- | --- |
| [`logic.rs`](../program/src/logic.rs) | 367 | Decides. Reads and writes the 129 bytes of a loan, checks the rules, calculates | No |
| [`actions.rs`](../program/src/actions.rs) | 273 | The seven actions: which accounts are checked, what is called, in which order | Only through the trait `Host` |
| [`lib.rs`](../program/src/lib.rs) | 165 | Connects them to Solana. Every method is one read, one write or one call. Decides nothing | Yes |

The reason for this split is the proof. `logic.rs` and `actions.rs` contain everything that decides about funds, and
nothing that is special to Solana. So a tool can translate them to the proof language Lean, and the
[proof](../proof/code/README.md) speaks about exactly this source. `lib.rs` is left. It is short, so that a person
can compare it line by line with what the proof assumes.

The program uses three libraries, all with a fixed version: `pinocchio` (the entry point and the account types),
`pinocchio-system` and `pinocchio-token` (the calls to the System and Token programs). It allocates no memory and
contains no `unsafe` block of its own.

## How a call runs

1. Solana calls the entry point in `lib.rs`. It accepts up to 9 accounts, one more than any action needs, so that a
   list that is too long is seen and refused.
2. `process_instruction` puts the program id and the accounts into a `Call` and hands them to `actions::run`.
3. `run` lets `logic::decode` check the call data: the first byte names the action, and each action has exactly one length.
4. The action runs. It either succeeds, or returns an error number. After an error Solana undoes the whole transaction.

## The record of a loan

A loan is an account of exactly 129 bytes. The constants at the top of `logic.rs` say where each field starts. The same
table with all sizes is in the [design](../DESIGN-V2.md#state-129-bytes-little-endian-fixed-for-ever).

Three fields carry most of the safety:

- **`phase`** says what may happen next. It only moves forward: Open, then Active, then Repaid or Defaulted; or from Open to
  Cancelled. An account full of zeros has phase 0, which every action refuses.
- **`sol_owed`** is the exact SOL that belongs to a party. It is never calculated from the balance, so SOL that somebody
  sends to the loan cannot change what is owed.
- **`usdc_paid`** becomes 1 with the USDC payout.

The six terms (side, kind, loan amount, collateral, repayment, duration) are 30 bytes in one block. They are copied once, in
`create`. After that they are read and compared, but never changed.

## The seven actions

The functions in `actions.rs` look alike: count the accounts, check the signer if the action needs one, load the loan (or derive
its address in `create`), let `logic` decide, then move funds and save. When the saving happens is explained in
[How funds move](#how-funds-move). `refund` changes nothing in the record, so it saves nothing.

### `create`

Makes an offer. It derives the address of the loan from the maker and a number, and refuses every other account. The System
program then makes the account. It refuses one that already has data or another owner, so no loan or receipt can be made
twice. SOL that somebody sent there before does no harm. The maker's side moves in: the collateral of a borrower, or the loan
and the fee of a lender (`logic::stake`). That function also refuses a loan amount that does not fit into 64 bits together
with its fee, for both sides, so that an offer can never fail for this reason later.

### `accept`

Starts the loan. The caller must send the terms again, and they must equal the stored ones byte for byte. So the loan
can only start with exactly the terms that the taker signed. Whether a website shows these terms correctly is outside the
program. The taker's side moves into the loan first. Then the loan amount goes to the borrower and the fee to
the treasury, always from the loan, never directly from the taker. The deadline is the present time plus the duration.

### `repay`

Ends the loan as repaid. Anybody can sign and pay. The terms and the borrower must equal the stored ones. The time plays
no part in the decision: a late repayment works as long as the phase is Active. It is only noted in the record (`ended_at`). Nobody is paid here. The repayment goes into the loan.

### `cancel` and `claim`

One function in `actions.rs`, because both only need the signer and the loan. `cancel` needs the maker and the phase Open. `claim` needs
the lender, the phase Active, and a time that is not before the deadline. Neither moves any funds.

### `pay_out`

Sends one coin to the person it belongs to. Nobody has to sign, because there is nothing to choose. `logic::receiver` decides:
the coin that was borrowed goes to the lender and the other one to the borrower. After a default it is the other way round.
After a cancel both are the maker. It works only in the three final phases.

- For SOL, `sol_owed` is set to 0 and saved first. Then exactly the old amount is paid.
- For USDC, everything in the loan's USDC account is paid, and that account is closed. Its deposit goes into the loan. Then
  `usdc_paid` is saved as 1.

### `refund`

Returns to the maker what the receipt does not need: normally the deposit of the loan's USDC account, and SOL that was sent by
mistake. It works only when no SOL is owed any more (`sol_owed` is 0) and the USDC payout was made (`usdc_paid` is 1), also if
no USDC was owed. The maker gets all SOL above the minimum that Solana asks for the 129 bytes. The rest stays, so the loan
remains as a receipt.

## How funds move

There is one way in and one way out per coin:

| Function | Direction | How |
| --- | --- | --- |
| `bring` | into the loan | The signer pays, by a call to the System program (SOL) or the Token program (USDC) |
| `send_sol` | out | The balances are changed directly. The receiver must be the stored key, or the treasury |
| `send_usdc` | out | A call to the Token program, to the ordinary USDC account (ATA) of the stored key or the treasury. That account must still belong to that key |

An amount of zero is not sent, and the accounts that would be used only for it are not looked at.

**The order matters.** Calls to other programs come first, and direct changes of SOL balances come last. The new state is saved
before such a direct change. In `accept` and `pay_out` you can check this line by line.

Additions and subtractions of funds cannot give a wrong number: `add` and `sub` return an error instead. Two places need no
such check: `refund` compares before it subtracts, and the sum in `fee` is always small enough. `overflow-checks` is also on in
`Cargo.toml`.

## Which accounts are checked

| Account | Check | Where |
| --- | --- | --- |
| The signer | has signed; is the stored maker or lender where that matters | `signed`, `logic::cancel`, `logic::claim` |
| The loan in `create` | equals the derived address | `is(h, l, &address)` |
| The loan elsewhere | belongs to this program and has 129 bytes | `load` |
| The loan's USDC account | equals the ATA of the loan, in every action that lists it | `usdc_account` |
| A receiver of SOL | equals the stored key or the treasury | `send_sol` |
| A receiver of USDC | equals the ATA of that key, and belongs to it | `send_usdc` |
| The source of a USDC payment | not by this program: the Token program refuses it if the signer may not spend from it | `bring` |
| The System and Token programs in the list | not compared: the calls always use the fixed addresses | `lib.rs` |

## Why it looks like this

**Why are numbers read byte by byte in loops?** The translation to Lean understands simple loops over bytes. Casts
of memory would be shorter, but they need `unsafe` code.

**Why is there no list of accounts with names?** An account is its place in the list: `let (taker, l, u, ...) = (0, 1, 2, ...)`.
This keeps `actions.rs` free of Solana types.

**Why do the payouts not happen inside `repay` and `claim`?** A broken account of one person could then block the other one.
Apart, it holds up only that person's own payout and the small refund of the maker, never what the other side is owed.

**Why are loans never closed?** A closed address could be used again, and an old approval could then hit a new loan. It also keeps a
public receipt.

**Why does a build without a network not compile?** With no network named, two addresses are missing; with both, they are defined
twice. So every build must name its network, and nobody gets the wrong USDC address because a setting was forgotten. The mainnet build stops on purpose, because its
treasury is not chosen yet.

## Questions to ask while reading

These are good questions for your own review, or for an AI that helps you:

1. Can any action pay somebody who is not stored in the loan, apart from the treasury?
2. Can the same amount be paid twice? What stops the second call?
3. Is there a phase in which nobody can do anything more, while funds are still owed?
4. What does each action do if two or more of its accounts are the same?
5. What happens at the exact second of the deadline?
6. What changes if somebody sends SOL or USDC to the loan at the worst moment?
7. Which statement about Solana must be true for the answer, and is it in the
   [list of assumptions](../proof/code/README.md#what-is-assumed)?

The tests ask the same questions with the built program. [VERIFICATION.md](../VERIFICATION.md) says how to run them. If you
find an answer that should worry us, please [tell us privately](../SECURITY.md).
