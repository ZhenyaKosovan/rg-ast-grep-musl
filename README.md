# rg-ast-grep-musl

Static `x86_64-unknown-linux-musl` binaries for:
- `rg` (`ripgrep 16.0.0`)
- `ast-grep` (`0.51.4`)
- `sg` (`0.51.4`)

Built in `rust:alpine` with `RUSTFLAGS="-C target-feature=+crt-static"` and stripped.

## Usage

```bash
mkdir -p ~/bin
tar xzf rg-ast-grep-musl-x86_64.tar.gz -C ~/bin
export PATH="$HOME/bin:$PATH"
```
