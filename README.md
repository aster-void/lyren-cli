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
  parses the rest for the command it reached. `--help` and `-h` anywhere
  before `--` show the help of the command at that point; `--version` and
  `-V` show the version of the root. The outcome is `run { path, found }`,
  `show string` or `refuse string`.
- `found` readers: `value_of`, `value_or`, `has`, `operand`.
- `message`, `usage`, `help` and `help_of`: the texts a program shows.

## Examples

`lyr build` builds every binary, under `.work/dev/<package>/<name>`.

- `app`: the `note` demo, with `note say` and `note tag`.
- `examples/count`: lines, words and bytes of files or the standard input, as
  with `wc`.
- `examples/todo`: tasks in a text file, with `add`, `list`, `done` and
  `remove`, and `--file` for another file.

```sh
lyr build
.work/dev/app/main say --loud hello world
.work/dev/app/main tag --tag=x hello world
printf 'a b\nc\n' | .work/dev/count/count
.work/dev/todo/todo add buy milk
.work/dev/todo/todo list
.work/dev/todo/todo done 1
.work/dev/todo/todo --help
```

## Layout

- `cli/frame.lyr`: the framework (`env.deps.cli.frame`).
- `app/main.lyr`: the `note` demo.
- `examples/count/main.lyr`: the `count` example.
- `examples/todo/main.lyr`: the `todo` example.
- `tests/cli.lyr`: the framework suite.

## What the examples ask for

Each example wants something that the framework does not do yet:

- `todo` writes `--file` in each of its subcommands: a common option that
  children inherit.
- `todo` chooses `todo.txt` when `--file` is missing: a default declared with
  the option.
- `todo` calls `parse.natural` for the task number: a positional argument
  whose value has a type.
- `count` lines its numbers up itself: a table of columns, or a general
  layout helper.

## Next

- Shell completion (bash, zsh, fish) generated from the same tree.
- Settings from environment variables and config files.
- A harness that runs a command against fixed input and checks stdout, stderr
  and the exit status.
- Output helpers: alignment, colours, tables and prompts.
- Options that stand before a subcommand, as in `note --verbose say hi`.
