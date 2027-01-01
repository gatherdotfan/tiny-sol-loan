# Contributing

Everybody can help. The most useful help is to check the program and to say what you found.

- **A security problem:** report it privately, as described in [SECURITY.md](SECURITY.md).
- **A mistake, a question or an idea:** open an
  [issue](https://github.com/gatherdotfan/tiny-sol-loan/issues).
- **A result of your own checks:** an issue is welcome, also when everything passed. Say which
  commit, system and tool versions you used. A build with the same hash on another system
  than those in the [devnet record](deployments/DEVNET.md) would help others most.

## Changes

- **The program is finished.** Its goal is to be as small as possible and very safe, so new
  features are not added to it. Report a bug instead of sending a changed program: every
  change to it needs new proofs and tests. Even a changed comment in `program/src` makes
  `proof/code/check.sh` refuse the source.
- **Tests, proofs and documents:** pull requests to `main` are welcome. Keep them small, and
  say how you tested them.

How to run the tests and proofs is in [VERIFICATION.md](VERIFICATION.md). If you change a
code sample in the [developer guide](docs/INTEGRATION.md), also run `tests/guide/run.sh`, after the steps in
[Prepare the tests](VERIFICATION.md#prepare-the-tests).

Never put keys, recovery phrases or private data into an issue or a commit. Contributions are under the
[MIT license](LICENSE).
