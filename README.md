# Solo Loan

A small Solana program for a loan between two people, secured by collateral. Borrow or lend
USDC with SOL as collateral, or SOL with USDC as collateral.

It is the first brick of [Tiny Brick](https://dev.tinybrick.xyz): small, open source programs that
each do one thing, and that anyone can check.

> [!WARNING]
> **Devnet only. Use test assets.** Devnet is the public test network of Solana,
> where coins have no value. Solo Loan is not on mainnet, the real network. The program on
> devnet is a test version that can still be changed. It has had no independent outside audit.
> You use it at your own risk, so check it yourself first. This page shows how.

- [How a loan works](#how-a-loan-works)
- [Why it is small](#why-it-is-small)
- [Check it yourself](#check-it-yourself)
- [Use it](#use-it)
- [Documentation](#documentation)
- [What is in this repository](#what-is-in-this-repository)

## How a loan works

```text
Offer open ----accept----> Loan running ----repay----> Repaid
    |                           |
    |                           +-----claim (from the deadline on)----> Defaulted
    +------cancel----> Cancelled
```

1. **Offer.** A borrower or a lender sets the amounts and the time to repay, and locks their
   side in the program at once.
2. **Accept.** The first person to accept gets the offer. The borrower receives the loan, the
   collateral stays locked, and the time starts.
3. **Repay or claim.** Anyone can repay, once and in full. If nobody has repaid by the deadline,
   the lender can claim the collateral. A late repayment still works until the lender claims.
4. **Withdraw.** Each side withdraws what it is owed. The program sends it only to that person.

**Example.** A lender offers 1,000 USDC for 30 days, for 10 SOL as collateral and 1,050 USDC
back. The lender locks 1,010 USDC: the loan and a fee of 1%. The lender always pays the fee, when
the loan starts. It goes to one fixed address, the treasury.

| What happens       | The borrower ends with                            | The lender ends with                  |
| ------------------ | ------------------------------------------------- | ------------------------------------- |
| The loan is repaid | the 10 SOL back, after paying 50 USDC of interest | 1,050 USDC, 40 more than the 1,010    |
| It is not repaid   | the 1,000 USDC                                    | the 10 SOL                            |
| Nobody accepts     | (there is no borrower)                            | their 1,010 USDC back, after a cancel |

Network fees and storage deposits come on top. The [guide](docs/GUIDE.md) shows all four kinds of
offers with every amount, and answers common questions.

Our treasury token is [$LEAN](https://explorer.solana.com/address/B2HU7PEkoKmhkMhfZa5tFN3YJdwLeLq6Fg85saoo111),
the token of Lean Client: we will use 50% of the fee to buy it. The program does not do this
itself, so here you have to trust us.

## Why it is small

Less code means less that can go wrong. The program is about 800 lines of Rust. There is no price
oracle, no liquidation, no partial repayment, no extension and no expiry of offers. There are no
admin functions: the code gives nobody the power to pause a loan, change its terms or move
its funds outside these rules.

One such power exists outside the code today: whoever holds the upgrade key can replace the
program on devnet. On mainnet the program will be made immutable, so that nobody can.

The risks that remain are written down. The most important ones:

- If prices move, the collateral can become worth less than the loan. No rule protects you.
- A borrower who repays too late can lose the whole collateral, also if it is worth much more than the loan.
- An offer stays open until somebody accepts it or its maker cancels it, also if prices move.
- The issuer of USDC can freeze accounts. A frozen account can block a USDC payment, in the worst case
  also a repayment. The lender can then still claim the collateral at the deadline.
- SOL or USDC sent directly to a loan address does not repay a loan.

All rules are in the [design](DESIGN-V2.md), with the complete list of
[accepted risks](DESIGN-V2.md#accepted-risks).

## Check it yourself

You do not have to trust us. These checks need no wallet and no funds, and each stands on its own.

| Question                                           | Check                                                 | You need                                            |
| -------------------------------------------------- | ----------------------------------------------------- | --------------------------------------------------- |
| What does the code do?                             | [Read it](#1-read-the-code)                           | A browser                                           |
| Is this the code that runs on devnet?              | [Rebuild and compare](#2-compare-it-with-devnet)      | Rust, Solana tools                                  |
| Are the rules safe, in every order of calls?       | [Proof of the rules](#3-check-the-proof-of-the-rules) | Lean, or only a browser                             |
| Does the Rust code follow the rules?               | [Proof of the code](#4-check-the-proof-of-the-code)   | Rust, Lean, a Mac with Apple Silicon, 10 GB of disk |
| Does the built program behave, also when attacked? | [Tests](#5-run-the-tests)                             | Rust, Solana tools, Python 3                        |

We ran all of them on a Mac with Apple Silicon. Checks 2, 3 and 5 also run on Linux (Ubuntu 24.04
on an ordinary PC processor), where GitHub repeats them after every change. For check 2,
GitHub compares the build with the hash recorded here, not with devnet itself. On our Mac, the proofs took about
3 minutes (check 3) and 4 minutes (check 4), and the tests about 8 minutes, plus the time to download
and install the tools.

You can also let an AI of your choice help. The [Verify page](https://dev.tinybrick.xyz/verify) of the test
site has a ready request for it. An AI can be wrong, so its report is help, not proof.

Start with a copy of the repository:

```sh
git clone https://github.com/gatherdotfan/tiny-sol-loan.git
cd tiny-sol-loan
```

Tools, for the checks that need them:

- [Rust](https://rustup.rs), used here: 1.100.0
- [Solana tools](https://docs.anza.xyz/cli/install), used here: 4.1.2. In the install command on
  that page, write `v4.1.2` in the place of the version
- [Lean](https://lean-lang.org/install/manual/): install `elan`, which then gets the right version,
  4.36.0
- Python 3

### 1. Read the code

The whole program is three files. Read them in this order:

1. [`actions.rs`](program/src/actions.rs): the seven actions, from offer to refund
2. [`logic.rs`](program/src/logic.rs): the checks, the fee and how a loan is stored
3. [`lib.rs`](program/src/lib.rs): the thin layer that connects them to Solana

The [code tour](docs/CODE-TOUR.md) explains them step by step.

### 2. Compare it with devnet

Build the program and download the one on devnet:

```sh
cd program
cargo build-sbf --arch v3 --tools-version v1.56 -- --features devnet --locked
solana program dump -u devnet 8aDAy3oHo9E6DEqE2iLKgdVH8eFRd1qfnzZYXYTiHo6K devnet.so
shasum -a 256 target/deploy/solo_loan.so devnet.so
cd ..
```

Both lines must show the same hash, today this one:

```text
e0f6c563c113b039924fe257800e1f214e2d81fa09c65e9ba413c16005fc7a9a
```

Equal hashes show that this source is what runs on devnet. They do not show that it is safe.
If yours differ, first compare your tool versions with the ones above. More: [DEVNET.md](deployments/DEVNET.md).

### 3. Check the proof of the rules

The rules of a loan are written as a small model in Lean, a language in which a computer checks
mathematical proofs. The theorems say, among other things, that only the right people get the
funds and that no funds are ever locked, in every order of calls. The second one has
conditions: the maker cancels an open offer, or the lender claims a loan that is not repaid by the
deadline; the USDC accounts of both people work; the issuer of USDC has not frozen the account of the
loan; and if the price of storage on Solana (rent) has risen, somebody adds the small missing amount
of SOL.

```sh
proof/spec/check.sh
```

The last line must be `specification: ok`. Read
[`Model.lean`](proof/spec/Model.lean) for the rules and
[`Theorems.lean`](proof/spec/Theorems.lean) for what is proved.

Without installing anything, you can see the two main theorems on the public Lean proof directory,
which checked them with its own computers:

- [Only the right people get the funds](https://proofs.leanclient.app/devnet/proofs/f2a6c7f0bed3efff1165623642fd7068ddee155ba8d635181762891c3d5be277)
- [No funds are ever locked](https://proofs.leanclient.app/devnet/proofs/2e1e02726b4c4997ff0f74111cb405c77360d7806ec7d67d1bd5ec1bac706b1f)

The directory is run by Lean Client, whose token is our treasury token. You do not have to trust it: the
commands above repeat the check on your own computer. The two pages name an older repository as their source,
which is no longer public. The same `Model.lean` is in this one.

This check is about the rules only, not about the Rust code. That is the next one.

### 4. Check the proof of the code

`actions.rs` and `logic.rs` are translated to Lean by a tool, and it is proved that they follow the
rules above. Install Rust and Lean first. The setup then downloads the translation tools into the folder
`artifacts/refine`. If it stops halfway, delete that folder and start it again.
The first command makes this version of Lean your default one.

```sh
elan default leanprover/lean4:v4.36.0
proof/setup.sh
proof/code/check.sh program
```

The last line must be `code: ok`. The [proof page](proof/code/README.md) says in plain
words what is proved, what is assumed and what is not covered.

### 5. Run the tests

The tests run the built program in a simulated network: whole loans, wrong accounts, attacks,
races and random calls.

```sh
python3 scripts/token-fixtures.py
tests/run-all.sh
```

The last line must be `ALL PASS`. More tests, also with a real validator and a Squads multisig, are in
[VERIFICATION.md](VERIFICATION.md).

### What these checks cannot show

- The proofs are about the rules and the Rust source, not about the compiled file. That file is
  tested, not proved.
- `lib.rs`, Solana itself and its token programs are assumed to work as described.
- Prices, wallets, the issuer of USDC and every website are outside the proofs.

[VERIFICATION.md](VERIFICATION.md) has the complete list. If you find a problem, please
[report it privately](SECURITY.md).

## Use it

- **On a website.** The test site is <https://dev.tinybrick.xyz>. Its code is not in this repository and not
  open source. The loans do not depend on it: they live in the program, and any other app can show,
  repay, claim and withdraw them.
- **From your own app, program or multisig.** The [developer guide](docs/INTEGRATION.md) has every
  account list, the bytes of every call and tested code samples.

## Documentation

| For whom                  | Document                                         | What it explains                                                  |
| ------------------------- | ------------------------------------------------ | ----------------------------------------------------------------- |
| Everybody                 | [Guide](docs/GUIDE.md)                           | Loans in plain words, with examples and common questions          |
| Readers of the code       | [Code tour](docs/CODE-TOUR.md)                   | The three source files, step by step, and why they look that way  |
| App and program builders  | [Developer guide](docs/INTEGRATION.md)           | Accounts, call data, recipes, error codes and a checklist         |
| Reviewers                 | [Design](DESIGN-V2.md)                           | All rules, the state layout and the accepted risks                |
| Reviewers                 | [Verification](VERIFICATION.md)                  | Everything that was proved and tested, and what was not           |
| Reviewers of the proofs   | [Proof of the code](proof/code/README.md)        | What is proved about the Rust source, and what is assumed         |
| Everybody                 | [One code, two networks](deployments/README.md)  | What differs between devnet and mainnet, and where it runs        |
| Everybody                 | [Devnet record](deployments/DEVNET.md)           | The addresses, the size and the hash of the program on devnet     |

## What is in this repository

| Folder                       | What it is                                                               |
| ---------------------------- | ------------------------------------------------------------------------ |
| [program](program)           | The program                                                              |
| [docs](docs)                 | The guides                                                               |
| [proof](proof)               | The Lean proofs about the rules (`spec`) and the Rust source (`code`)    |
| [tests](tests)               | The tests of the compiled program, of the guide and with a validator     |
| [scripts](scripts), [fixtures](fixtures) | Get the token programs that the tests load, and a record of Squads on devnet |
| [deployments](deployments)   | One code, two networks: where the program runs                           |

Problems: [SECURITY.md](SECURITY.md). Mistakes and ideas: [CONTRIBUTING.md](CONTRIBUTING.md). The code is
under the [MIT license](LICENSE); the libraries that it uses have their own licenses.
