# Solo Loan on devnet

This is a record of a test deployment. It is not an approval for production and not a security certificate. The
upgrade authority was kept, so the program can still change. Check the present state on the network.

| Field | Value |
| --- | --- |
| Program | `8aDAy3oHo9E6DEqE2iLKgdVH8eFRd1qfnzZYXYTiHo6K` |
| ProgramData | `Chw2X8vq73HEcNr6kuD42tago312pKjQuhKLzunqThUA` |
| Recorded upgrade authority | `7UYjvyr5D4yK1Lsbwbee8mDFymchmQpifoWpDJjSFzE5` |
| Fee treasury on devnet | `7UYjvyr5D4yK1Lsbwbee8mDFymchmQpifoWpDJjSFzE5` |
| USDC mint on devnet | `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU` |
| Deployment slot | `536509695` |
| Size | 34,408 bytes |
| SHA-256 | `e0f6c563c113b039924fe257800e1f214e2d81fa09c65e9ba413c16005fc7a9a` |

[Program on Explorer](https://explorer.solana.com/address/8aDAy3oHo9E6DEqE2iLKgdVH8eFRd1qfnzZYXYTiHo6K?cluster=devnet)

## Build the same file

With Rust 1.100.0 and the Solana tools 4.1.2, whose build command calls itself cargo-build-sbf 4.1.0, in the folder of this repository:

```sh
(cd program && cargo build-sbf --arch v3 --tools-version v1.56 -- --features devnet --locked)
shasum -a 256 program/target/deploy/solo_loan.so
solana program dump -u devnet 8aDAy3oHo9E6DEqE2iLKgdVH8eFRd1qfnzZYXYTiHo6K devnet.so
shasum -a 256 devnet.so
```

Both hashes must be the one above. This was done on macOS with Apple Silicon and on Linux (Ubuntu 22.04 and 24.04,
x86-64). Equal hashes show that the files are the same. They do not show that the program is safe.

Two more values help to compare the source without building it:

| Source | Value |
| --- | --- |
| Git tree of the folder `program` | `7d124a3242598446dc1a5078d2dbe476ec86dfe5` |
| SHA-256 of `program/Cargo.lock` | `3288f77bec1d4e7d2f9a8011a082544a5ff31a0bdb383b15c61ac68a6b7a8718` |

`git rev-parse HEAD:program` and `shasum -a 256 program/Cargo.lock` print them.

The **Verify** page of the [test site](https://dev.tinybrick.xyz/verify) compares the program on the network with the
same hash. It asks two servers, and shows a match only when both report the same program.

## Read it from the network yourself

Without the Solana tools, any client can check the same:

1. Derive ProgramData from the 32-byte program address as the seed, under the loader
   `BPFLoaderUpgradeab1e11111111111111111111111`. Read the program and ProgramData accounts at the commitment `finalized`.
2. The program account must be executable, belong to the loader and have 36 bytes: the number 2 (u32), then the
   address of ProgramData.
3. ProgramData must belong to the loader and have 34,453 bytes. It starts with the number 3 (u32) and the slot of the last deployment (u64).
   Byte 12 is 1 if there is an upgrade authority, whose address follows, and 0 if nobody can change the program.
4. The program file starts at byte 45 and goes to the end. Its SHA-256 must be the one above. Do not cut off zeros at the end.

## An older program

An earlier loan program with other rules, `62DQiA9GMgbBFTztCxdq82szSbdyUzy8skaaABa4fqFV`, is also on devnet. This
repository does not describe it. Do not use it.
