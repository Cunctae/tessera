# Tessera

Reads files in the [Design Tokens format, version 2025.10](https://www.designtokens.org/TR/2025.10/format/), into typed values. Token files are treated as untrusted input.

A *tessera* is a single tile in a mosaic. It is the token layer of [Forma](https://github.com/Cunctae/forma) and also works on its own.

```toml
cunctae-tessera = { git = "https://github.com/Cunctae/tessera" }
```

```rust
let tokens = cunctae_tessera::load(&[("tokens.json", &text)])?;
```

## Contributing

Commits follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). Turn on the commit message check after cloning:

```sh
git config core.hooksPath .githooks
```

To report a vulnerability, follow [SECURITY.md](SECURITY.md) instead of opening an issue.

## License

[MIT](LICENSE)

Tessera is part of [Cunctae](https://github.com/Cunctae), Latin for "all".
