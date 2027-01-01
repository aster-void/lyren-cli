# lyren-cli

A command line framework for [Lyren](https://github.com/lyren-lang/lyren), in
progress. A program describes its command line as a tree of values; the
framework reads the arguments and says what to do next: run a command, show
help or a version, or show a refusal.

## What works today

- `spec`, `flag`, `argument`: one command's command line as values.
- `command`: `leaf spec` for a command that runs, or `group (spec, children)`
  for one that holds subcommands.
- `parse`: reads settings (after `=`, the next argument, or a short name) and
  switches for one spec. `--` ends the options.
- `interpret`: walks the tree while the first words name a subcommand, then
  parses the rest for the command it reached. It also answers `--help` and
  `-h` with the help of the command at that point, and `--version` and `-V`
  with the version of the root. The outcome is `run { path, found }`,
  `show string` or `refuse string`.
- `found` readers: `value_of`, `has`, `operand`.
- `message`, `usage`, `help` and `help_of`: the texts a program shows.

The `app` package is a demo command, `note`:

```sh
lyr task build
.work/dev/app/main --help
.work/dev/app/main say --loud hello world
.work/dev/app/main tag --tag=x hello world
.work/dev/app/main say --help
```

## Layout

- `cli/frame.lyr`: the framework (`env.deps.cli.frame`).
- `app/main.lyr`: the `note` demo: a root with `say` and `tag`.
- `tests/cli.lyr`: the framework suite.

## Next

- Shell completion (bash, zsh, fish) generated from the same tree.
- Settings from environment variables and config files.
- A harness that runs a command against fixed input and checks stdout, stderr
  and the exit status.
- Output helpers: alignment, colours, tables and prompts.
- Options that stand before a subcommand, as in `note --verbose say hi`.
