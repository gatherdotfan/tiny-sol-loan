# Solo Loan: guide

This guide explains a loan in plain words. You do not need to know how to program. If you want to build
something with the program, read the [developer guide](INTEGRATION.md).

**Devnet only. Use test assets.** The program is not on mainnet, it has had no independent outside audit, and on
devnet it can still be changed.

- [The idea](#the-idea)
- [The people](#the-people)
- [The four kinds of offers](#the-four-kinds-of-offers)
- [How a loan can end](#how-a-loan-can-end)
- [What it costs](#what-it-costs)
- [Before you make or accept an offer](#before-you-make-or-accept-an-offer)
- [Common questions](#common-questions)
- [Words](#words)

## The idea

Two people make one loan. One of them gets USDC or SOL and locks an agreed amount of the other coin as collateral. The
collateral is usually worth more than the loan, but the program does not check this. If the loan is repaid, the
collateral goes back. If nobody has repaid by the deadline, the lender can take it.

A program on Solana holds the funds in between. It follows fixed rules and has no function with
which a person could make an exception. On devnet the program itself can still be replaced.

Only two pairs exist:

| You borrow | The collateral is |
| --- | --- |
| USDC | SOL |
| SOL | USDC |

## The people

| Who | What they do |
| --- | --- |
| **Borrower** | Locks the collateral, gets the loan, and repays it to get the collateral back |
| **Lender** | Gives the loan and pays the fee. Gets the repayment, or the collateral if nobody repays |
| **Maker** | The one who makes the offer. This can be the borrower or the lender |
| **Taker** | The one who accepts it, and so becomes the other side |

The maker chooses five things: which coin is borrowed, the loan amount, the collateral, the amount to pay back, and the
time to repay. Nobody can change them afterwards, also not the maker. To change an offer, cancel it and make a new one.

The program has no interest rate. Interest is the difference between what is borrowed and what is paid back. The lender
earns this interest minus the fee. In the examples below this is 40 USDC or 0.9 SOL. If the interest is smaller than the fee,
the lender loses a little even when the loan is repaid.

## The four kinds of offers

Every offer locks the maker's side at once, so the maker does not have to sign again when somebody accepts. The examples show
what each person pays. Network fees and storage deposits come on top.

**1. A lender offers USDC.** 1,000 USDC for 30 days, 10 SOL as collateral, 1,050 USDC back.

| Step | Lender (maker) | Borrower (taker) |
| --- | --- | --- |
| Offer | locks 1,010 USDC: the loan and the fee | |
| Accept | the fee of 10 USDC goes to the treasury | locks 10 SOL, gets 1,000 USDC |
| Repay | | pays 1,050 USDC |
| Withdraw | gets 1,050 USDC | gets 10 SOL |

**2. A borrower asks for USDC.** The same loan, offered by the other side.

| Step | Borrower (maker) | Lender (taker) |
| --- | --- | --- |
| Offer | locks 10 SOL | |
| Accept | gets 1,000 USDC | pays 1,010 USDC: the loan and the fee |
| Repay | pays 1,050 USDC | |
| Withdraw | gets 10 SOL | gets 1,050 USDC |

**3. A lender offers SOL.** 10 SOL for 30 days, 1,500 USDC as collateral, 11 SOL back.

| Step | Lender (maker) | Borrower (taker) |
| --- | --- | --- |
| Offer | locks 10.1 SOL: the loan and the fee | |
| Accept | the fee of 0.1 SOL goes to the treasury | locks 1,500 USDC, gets 10 SOL |
| Repay | | pays 11 SOL |
| Withdraw | gets 11 SOL | gets 1,500 USDC |

**4. A borrower asks for SOL.** The same loan, offered by the other side.

| Step | Borrower (maker) | Lender (taker) |
| --- | --- | --- |
| Offer | locks 1,500 USDC | |
| Accept | gets 10 SOL | pays 10.1 SOL: the loan and the fee |
| Repay | pays 11 SOL | |
| Withdraw | gets 1,500 USDC | gets 11 SOL |

## How a loan can end

| End | When | Who gets what |
| --- | --- | --- |
| **Cancelled** | The maker cancels while nobody has accepted | The maker gets everything back that was locked, with the fee |
| **Repaid** | Somebody pays back the full amount, before the deadline or later, but before the lender claims | The lender gets the repayment, the borrower the collateral |
| **Defaulted** | The deadline is reached, nobody has repaid, and the lender claims | The lender gets the collateral. The borrower keeps the loan and owes nothing more |

Ending a loan and paying it out are separate steps. Repay, claim and cancel only decide who gets what. Then each
person's funds wait in the loan until somebody starts the payout. Anybody can start it, but it can only go to the right
person. An app may add your own payout to a repayment or a claim. If that fails, send the repayment or the claim alone at
once: a problem with a payout must never stop it.

There is no time limit for a withdrawal.

**The deadline does not end a loan by itself.** An unpaid loan keeps running until somebody repays it or the lender claims.
So a borrower who is late can still repay, and is in a race with the lender.

## What it costs

**The fee.** 1% of the loan amount, rounded up to the smallest unit of the coin. The lender pays it on top of the loan when
the loan starts. An offer that is cancelled costs no fee, but the deposit for the loan (see below) does not come back.

**The storage deposit.** Solana asks for a deposit for every account. The maker of an offer pays it for two accounts: the
loan itself, and the loan's USDC account. On devnet this was in December 2026:

| Part | Amount | What happens to it |
| --- | --- | --- |
| The loan | 0.000661775 SOL | stays for ever, also after a cancel, because the loan is kept as a receipt |
| The loan's USDC account | 0.000754475 SOL | goes back to the maker in a last step, after both sides were paid. Anybody can start it |

The network sets these prices and can change them. If they rise during a loan, less or nothing comes back. If a person who must receive USDC has no USDC account yet, whoever
sends that transaction pays the deposit for it.

**Network fees.** Solana takes a small fee for every transaction, also for one that fails.

## Before you make or accept an offer

- **Compare the value of both sides yourself.** The program knows no prices and does not judge the terms. It accepts a loan
  without interest or without collateral, a repayment far above the loan, and even a loan amount of zero. With a time of zero
  the lender can take the collateral at once, and the borrower gets no chance to repay.
- **Think about what happens if the price moves.** If the collateral becomes worth less than the repayment, the borrower may
  decide not to repay. If it becomes worth much more, the borrower can still lose all of it by paying late.
- **An open offer stays open.** If prices move, somebody can accept an old offer that is bad for you now. Cancel what you no
  longer want.
- **The time starts when somebody accepts**, not when the offer is made. Nobody sends you a message. Look often, above
  all with a short time to repay.
- **Do not wait for the last minute.** The network can be busy or stop for a while, and the deadline does not move.
- **Keep a little SOL in your wallet.** You need it for network fees. The network can also refuse a payment that would leave
  the wallet almost empty, and that can stop a repayment in SOL.
- **Never send SOL or USDC straight to a loan address.** It does not repay the loan, so you would pay twice. At the end the
  SOL goes to the maker, and the USDC to the person who gets the USDC of the loan. That may be the other person. Other coins
  are stuck for ever, and so is USDC that was sent to a wrong account of the loan.
- **Never give your USDC account to somebody else.** USDC can only be paid to the ordinary USDC account of your wallet. If
  that account is missing, it can be made again. If it is frozen, your USDC waits until it is unfrozen. If it belongs to
  somebody else, your USDC can wait for ever.

The complete list is in the [accepted risks](../DESIGN-V2.md#accepted-risks).

## Common questions

**Can the other person stop me from getting my funds?**
No. Repaying, claiming and both payouts need nothing from the other side. Only the return of the maker's small deposit comes
after both payouts. If the other person's USDC account does not work, this deposit has to wait, possibly for ever.

**Can funds get stuck?**
In normal use there is always a way out: the maker cancels an open offer, or the lender claims an unpaid loan from the
deadline on. Then anybody can start the payouts. This is [proved](../proof/code/README.md) for the source code, under written
conditions. The most important exceptions are outside the program:

- The issuer of USDC can freeze a person's USDC account. Then that person's USDC waits until the account is unfrozen.
- The issuer can also freeze the USDC account of the loan. Then the USDC inside waits. If USDC was borrowed, nobody can repay
  while it is frozen, and the lender can still take the SOL collateral from the deadline on.
- If you gave your USDC account to somebody else, your USDC can wait for ever.

A freeze of USDC cannot stop the payout of SOL.

**Can I repay a part of the loan, or make it longer?**
No. There is one repayment, in full. For a longer loan, repay this one and make a new one.

**Can I repay early?**
Yes, at any moment. The amount stays the same.

**Can somebody else repay for me?**
Yes. Anybody can pay the full amount. The collateral still goes to the borrower.

**Can I make an offer for one person only?**
No. The first one to accept gets it.

**What happens if the lender does nothing after the deadline?**
The loan keeps running, without a time limit, and the collateral stays locked. The borrower can still repay and get it back.
The lender can still claim at any later time.

**Is there a liquidation if the price falls?**
No. Before the deadline nobody can take the collateral, whatever the price does.

**Can the people behind the program take funds or stop a loan?**
The code has no function for that. The owner of the treasury could make new loans fail by breaking the account that receives
the fee, but running loans, payouts and cancelling would still work. On devnet the program itself can still be replaced by
whoever holds the upgrade key. On mainnet it will be made immutable, so that this is no longer possible.

**What happens if the website disappears?**
The loans stay on Solana. Any other app can show, repay, claim and pay out the same loans. The
[developer guide](INTEGRATION.md) says how.

**Is my loan private?**
No. Everything on Solana is public: the addresses, the amounts, and how the loan ended. The receipt stays for ever.

**Does a good history in the receipts show that somebody is honest?**
No. Anybody can make loans with themselves.

**Has it been audited?**
No, there was no independent outside audit. [Verification](../VERIFICATION.md) says what was proved and tested, and
what was not.

## Words

| Word | Meaning |
| --- | --- |
| **Claim** | The lender ends an unpaid loan, from the deadline on |
| **Collateral** | What the borrower locks, and loses if nobody repays |
| **Deadline** | The moment of accepting plus the time to repay, by the clock of the network |
| **Devnet, mainnet** | The test network and the real network of Solana |
| **Immutable** | Nobody can change the program any more |
| **Lamport** | The smallest unit of SOL: 0.000000001 SOL |
| **Payout** | The step that sends funds from a loan to the person they belong to. Websites call it a withdrawal |
| **Receipt** | The record of a loan or offer. It stays on Solana for ever |
| **Treasury** | The one fixed address that receives the fee |
