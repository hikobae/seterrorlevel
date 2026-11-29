# seterrorlevel

A tiny Rust CLI that exits with the given integer status code (ERRORLEVEL).

## Usage

```bat
seterrorlevel 3
echo %ERRORLEVEL%
```

- Only the first argument is used; extra arguments are ignored.
- Missing, non-numeric, or out-of-range (`i32`) arguments exit with `0`.
- Targets Windows. On Unix-like systems the exit code is truncated to 8 bits.

## Build

```sh
cargo build --release
```

## License

This project is licensed under the MIT License.

Third-party dependency licenses are listed in
[LICENSE-THIRD-PARTY.md](LICENSE-THIRD-PARTY.md).

## Author

TAKAHASHI Satoshi <hikobae@gmail.com>
