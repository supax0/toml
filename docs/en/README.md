<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# toml

**Read and write TOML**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Reads configuration files in TOML 1.0 into a document of tables and values, and writes documents back as TOML.

## Features

- Tables, arrays, arrays of tables and inline tables
- Dates and times are checked for validity
- Numbers and dates keep the text they were written with
- Nesting is limited to 512 levels

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add toml
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `toml.parser` | `تومل.محلل` | Parsing, documents and values |
| `toml.writer` | `تومل.كاتب` | Writing |

## Notes

- Comments and the original layout are not kept when a document is written back.

## License

[MIT](../../LICENSE)
