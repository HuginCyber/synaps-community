# synaps-community

Community WASM vulnerability-detection modules for the [Hugin](https://hugin.nu) scanner.

Install and update modules with `hugin scanner install <name>` and
`hugin scanner update`. Each module runs in a Wasmtime sandbox with fuel limits
and memory caps.

## Writing a module

Use the `hugin-scanner-guest` SDK. A module implements the `Context` trait and
compiles to `wasm32-unknown-unknown`. The guest SDK docs are at
[hugin.nu/docs](https://hugin.nu/docs).

## Links

- [hugin.nu](https://hugin.nu): Hugin website
- [HuginCyber/Hugin](https://github.com/HuginCyber/Hugin): community hub for
  issues, discussions and releases
- [X / Twitter](https://x.com/HuginCyber): @HuginCyber
- [LinkedIn](https://www.linkedin.com/company/hugin-cyber): Hugin Cyber

## License

MIT. Modules remain the property of their authors.
