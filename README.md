# mycelium-workflows

Reusable workflow implementations for [Mycelium](https://github.com/mycelium-sh/mycelium) networks. `myc init` scaffolds thin caller stubs into each repo; the behaviour lives here, so upgrading a network means moving a tag rather than editing every repo.

**These must be published before a network can be created.** A caller stub names one of these files with `uses:`, and GitHub resolves that when it *parses* the workflow — before any `if:` is evaluated. A stub pointing at a ref that does not exist is not inert; it is an invalid workflow file that fails on every trigger. `myc init` preflights this (D38).

## Versioning

Immutable `v1.x.y` tags; `v1` floats to the newest compatible release. Caller stubs default to `@v1`; `myc init --pin-sha` rewrites them to 40-hex SHA pins for supply-chain-sensitive networks.

## License

MIT (D14) — everything Mycelium writes into your repositories is MIT, even though the `myc` CLI itself is AGPL-3.0.
