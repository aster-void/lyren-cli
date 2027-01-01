# lyren-cli

A command line framework for [Lyren](https://github.com/lyren-lang/lyren), in
progress. A program describes its command line as a value; the framework reads
the arguments and says what to do next: run a command, show help or a version,
or show a refusal.

## What works today

- `spec`, `flag`, `argument`: the command line as values.
- `parse`: reads settings (after `=`, the next argument, or a short name) and
  switches. `--` ends the options.
- `interpret`: also answers `--help`, `-h`, `--version` and `-V` before `--`.
- `outcome`: `run found`, `show string` or `refuse string`.
- `found` readers: `value_of`, `has`, `operand`.
- `message`, `usage` and `help`: the texts a program shows.

The `app` package is a demo command, `note`:

```sh
lyr task build
.work/dev/app/main --help
.work/dev/app/main --loud --tag=x hello world
```

## Layout

- `cli/frame.lyr`: the framework (`env.deps.cli.frame`).
- `app/main.lyr`: the `note` demo and the type of `main`.
- `tests/cli.lyr`: the framework suite.

## Next

- Subcommands: a command tree with a handler at each leaf.
- Shell completion (bash, zsh, fish) generated from the same spec.
- Settings from environment variables and config files.
- A harness that runs a command against fixed input and checks stdout, stderr
  and the exit status.
- Output helpers: alignment, colours, tables and prompts.
