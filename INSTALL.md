# Install CSV-Chef from a release ZIP

You only need the `csv-chef` executable. You don't need Go to run it.

Use the [release ZIP](https://github.com/dstockto/csv-chef/releases) for your
system. Run `uname -s` and `uname -m` in a terminal to check.

| System (`uname -s` / `uname -m`) | ZIP name begins with |
| --- | --- |
| macOS on Apple silicon (`Darwin` / `arm64`) | `csv-chef-darwin-arm64-` |
| macOS on Intel (`Darwin` / `x86_64`) | `csv-chef-darwin-amd64-` |
| Linux on x86-64 (`Linux` / `x86_64`) | `csv-chef-linux-amd64-` |
| Linux on 32-bit ARM (e.g. `Linux` / `armv7l`) | `csv-chef-linux-arm-` |

Extract the ZIP. Open a terminal in the folder containing this file and try
the program there.

```sh
chmod +x ./csv-chef
./csv-chef --help
```

To run `csv-chef` from any directory, install it for your user. This replaces
any previous copy at `$HOME/.local/bin/csv-chef`.

```sh
mkdir -p "$HOME/.local/bin"
install -m 755 ./csv-chef "$HOME/.local/bin/csv-chef"
export PATH="$HOME/.local/bin:$PATH"
csv-chef --help
```

The `export` command applies to the current terminal. If `$HOME/.local/bin`
isn't already on your `PATH`, add that line to your shell's startup file
(e.g. `~/.zshrc` for zsh or `~/.bashrc` for interactive Bash shells).

See [README.md](README.md) for example recipes and commands.
