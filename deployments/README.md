# One code, two networks

Solo Loan has one source for both networks of Solana: the folder [program](../program), on the branch `main`.
Whoever builds it must name the network. Only two addresses depend on it, and both are in
[lib.rs](../program/src/lib.rs):

| What | Devnet, the test network | Mainnet, the real network |
| --- | --- | --- |
| USDC, the coin (`MINT`) | `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU` | `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` |
| Who gets the fee (`TREASURY`) | `7UYjvyr5D4yK1Lsbwbee8mDFymchmQpifoWpDJjSFzE5` | not published yet |

All rules are the same. Because the addresses differ, the two compiled files have different hashes.

| Network | State | Record |
| --- | --- | --- |
| Devnet | Running, for tests. It can still be changed. | [DEVNET.md](DEVNET.md) |
| Mainnet | Not launched. The mainnet build stops with an error, because its treasury is not chosen. | None yet |

A record names the program address, the size and hash of the compiled file, and how to build and compare it. If
mainnet has no record here, every program on mainnet that calls itself Solo Loan is not ours.
