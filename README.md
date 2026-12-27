<img src="assets/icon.svg" width="64" height="64" alt="">

# btree

A [Blood](https://blood-lang.org) rewrite of GNU `tree` (2.3.1): it lists the contents of a
folder as an indented tree and totals how many directories and files it printed.

```console
$ btree src
src
├── big.bin
├── deep
│   └── er
│       └── leaf.txt
├── docs-link -> ../docs
└── run.sh

2 directories, 3 files
```

## Build and run

Blood 0.0.22 or newer is required (`blood --version`).

```console
$ blood build -o btree        # compile the binary (btree.exe on Windows)
$ blood test                  # run the test suite
$ ./btree [OPTIONS] [PATH]...
```

On Windows, use Blood's `windows-x86_64` toolchain archive, add its `bin` folder to `PATH`,
and build with `blood build -o btree.exe`. Each release also ships `btree-windows-x86_64.zip`
holding `btree.exe`. Files with the Windows hidden attribute are skipped unless `-a` is given.

`blood run -- [PATH]...` builds and runs it in one step. With no `PATH`, the tree of `.` is
printed.

## Options

Listing: `-a`, `-d`, `-l`, `-f`, `-x`, `-L N`, `-R`, `-P pattern`, `-I pattern`, `--gitignore`,
`--gitfile FILE`, `--ignore-case`, `--matchdirs`, `--metafirst`, `--prune`, `--info`,
`--infofile FILE`, `--noreport`, `--charset X`, `--filelimit N`, `--condense`, `-o FILE`.

File details: `-q`, `-N`, `-Q`, `-p`, `-u`, `-g`, `-s`, `-h`, `--si`, `--du`, `-D`,
`--timefmt fmt`, `-F`, `--inodes`, `--device`, `--acl`, `--selinux`.

Sorting: `-v`, `-t`, `-c`, `-U`, `-r`, `--dirsfirst`, `--filesfirst`, `--sort X`.

Drawing and output: `-i`, `-A`, `-S`, `-n`, `-C`, `--compress N`, `-X` (XML), `-J` (JSON),
`-H baseHREF` (HTML, plus `-T`, `--nolinks`, `--hintro`, `--houtro`), `--hyperlink`,
`--scheme`, `--authority`.

Input: `--fromfile`, `--fromtabfile`, `--fflinks` (a file argument, or standard input with no
argument).

Colour is used on a terminal unless `NO_COLOR` is set; `-C` forces it and `-n` turns it off.
Paths that cannot be read are marked `[error opening dir]` and make the program exit with
status 2. `-s` and `-D` share one cell, as in `[       4096 Dec 23 18:46]`.

`-U` leaves the sort off; Blood's `std.sys.Fs.list` reports names sorted, so the directory's
raw `readdir` order is not recovered.

## Layout

- [main.blood](main.blood) — the command-line surface, option mapping and entry point
- [model.blood](model.blood) — the node, tally and rule types
- [options.blood](options.blood) — the resolved options and formats
- [scan.blood](scan.blood) — walking, filtering, gitignore, virtual inputs and sorting
- [render.blood](render.blood) — text connectors, metadata cells and labels
- [formats.blood](formats.blood) — JSON, XML and HTML output
- [textfmt.blood](textfmt.blood) — permissions, sizes, dates and colour styles
- [timefmt.blood](timefmt.blood) — `--timefmt` and the default date shapes
- [patterns.blood](patterns.blood) — `-P`/`-I` and gitignore globs
- [sys.blood](sys.blood) — small stat helpers
- [formats_tests.blood](formats_tests.blood) — renderer, glob, size and gitignore tests

Created in [T3 Code](https://t3.codes).
