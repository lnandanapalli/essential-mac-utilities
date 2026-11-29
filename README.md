# Essential macOS Utilities

A small collection of useful command-line utilities for macOS that fill gaps in the default toolset.

![macOS](https://img.shields.io/badge/platform-macOS-blue)
![Shell](https://img.shields.io/badge/language-Shell-green)
![License](https://img.shields.io/badge/license-MIT-blue)

## Utilities

### `tree`

A pure-Zsh implementation of the popular directory visualization utility.

```text
.
├── LICENSE
├── README.md
├── dontsleep
└── tree

0 directories, 4 files
```

**Usage**

```bash
./tree [options] [directory ...]
```

**Options**

| Option | Description |
|---|---|
| `-a` | Include hidden files and directories |
| `-d` | Display directories only |
| `-f` | Print full paths |
| `-C` | Colorize directories, symlinks, and executables |
| `-L level` | Limit traversal to the specified depth |
| `-I pattern` | Exclude entries matching a glob pattern; separate patterns with `\|` |
| `--noreport` | Suppress the final directory and file count |
| `-h`, `--help` | Show help |

**Examples**

```bash
./tree
./tree -a
./tree -L 2 -I "node_modules|.git" ~/Projects
./tree -d -C /Applications
```

The file can also be sourced into Zsh to define a `tree` shell function:

```bash
source ./tree
```

### `dontsleep`

Keep a Mac awake using macOS `caffeinate`, for a duration or until a specific clock time.

By default, sleep prevention stops when the Mac is running on battery and its charge falls below 10%. Set `DONTSLEEP_MIN_BATTERY` to change the threshold or use `--always` to ignore battery level.

**Usage**

```bash
./dontsleep [-a|--always] <duration | time>
```

**Duration examples**

```bash
./dontsleep 90          # 90 seconds
./dontsleep 2m
./dontsleep 1h30m
./dontsleep 2d
```

**Clock-time examples**

```bash
./dontsleep 6am
./dontsleep 6:00am
./dontsleep 11:30pm
```

A supplied clock time refers to the next occurrence. If it has already passed today, `dontsleep` schedules it for tomorrow.

**Options**

| Option | Description |
|---|---|
| `-a`, `--always` | Ignore battery level and stay awake for the full duration |
| `-h`, `--help` | Show help |

**Battery threshold**

```bash
DONTSLEEP_MIN_BATTERY=20 ./dontsleep 5h
./dontsleep --always 8h
```

## Installation

Clone the repository:

```bash
git clone https://github.com/lnandanapalli/essential-mac-utilities.git
cd essential-mac-utilities
```

Make the utilities executable:

```bash
chmod +x tree dontsleep
```

Optionally, add them to your `PATH`:

```bash
mkdir -p ~/.local/bin
ln -sf "$(pwd)/tree" ~/.local/bin/tree
ln -sf "$(pwd)/dontsleep" ~/.local/bin/dontsleep
```

Make sure `~/.local/bin` is included in your `PATH`:

```zsh
export PATH="$HOME/.local/bin:$PATH"
```

## Requirements

- macOS
- Zsh
- `caffeinate` and `pmset` for `dontsleep` (included with macOS)

## Contributing

Contributions are welcome. Please open an issue or submit a pull request with a clear description of the proposed change.

## License

This project is licensed under the [MIT License](LICENSE).
