# CLI Standards — Rationale

Reasons for the rules in `cli.md`. Each heading below matches the heading of the same name
in `cli.md`, and each labeled entry gives the reason for the rule with the same label
there. This file states no obligation of its own: the rules are in `cli.md`.

GNU-style long options and subcommands are the convention most command-line users and
scripts already know, so following it lets them use a new tool without learning a private
syntax. The file standardizes capabilities only where they exist, because forcing features
onto every CLI would be an unrequested provision; the version flag is the exception
because every running tool must be identifiable (`standard.md` Version Display).

## Command Structure

- **Consistent invocation order**: Matching the widely established command shape lets users operate the tool without consulting its manual each time, and keeps global flags unambiguously apart from subcommand flags and target arguments.

## Option Form

- **Canonical long options**: Long options make scripts self-documenting, and accepting both value forms matches GNU-style parsing that users and scripts already expect.
- **Single option prefix style**: Platform-specific prefixes such as `/silent` collide with POSIX absolute paths in cross-platform shells.
- **Short forms only for frequent options**: Single letters are a small, finite space; reserving them for routinely typed options keeps them available where they save the most typing.
- **End-of-options separator**: Filenames and values beginning with `-` can then be passed without being mistaken for options.

## Reserved and Conventional Options

Reserved names give the same feature the same flag across tools, so users do not have to
look it up.

- **Preserve `-v` / `-V` distinction**: Users checking a version by habit type the flag other tools use; keeping each letter's meaning fixed prevents muscle-memory mistakes such as running in verbose mode instead of printing the version.
- **Last flag wins between `--verbose` and `--quiet`**: Preset flags in shell aliases and wrapper scripts can then be overridden by adding a flag later on the command line.

### Conventional Feature Options

Conventional names let users and scripts guess an option correctly; invented synonyms make
each tool a new vocabulary to memorize.

## Version Output

- **Print the version and exit**: Callers and scripts can query any tool's version the same way without running any work, and an exit code of 0 tells them the query succeeded.

## Subcommands

- **Use subcommands only for distinct operations**: A wrapper verb on a single-purpose tool adds typing without adding meaning.
- **Shallow verb or target-noun hierarchy**: Shallow, consistently named command paths stay predictable and discoverable; deep command trees hide commands.
- **Uniform naming across subcommands**: One name per meaning lets callers apply what they learned on one subcommand to all of them, instead of memorizing synonyms.

## Help Output

Help on the terminal lets users confirm correct syntax and options without looking for
external documentation.

- **Per-level help**: Users ask for help at the level where they are stuck; help available only at the root forces them to search through it.
- **Required help content**: These five items answer what the tool does, how to call it, what it offers, and what a working call looks like, which is what a user at the terminal needs.
- **Meaningless zero-argument invocation**: Printing the full help on a mis-invocation floods the terminal; a brief usage line still tells the user what went wrong, and exit code 2 signals the usage error to calling scripts. The `<app>: <message>` prefix is unnecessary because the usage line itself already names the command.

## Standard Streams

- **Separate data from diagnostics**: Output passed through a pipe or into a parser breaks when logs and errors are mixed into it.
- **Clean structured output**: A single stray line outside the payload makes the whole output unparseable.

## Exit Codes

Calling scripts and CI branch on exit codes, so the codes must mean the same thing for every
command.

- **No silent partial success on exit 0**: A caller that receives 0 treats the whole operation as done; partial completion reported as success hides the items that failed.
- **Document custom exit codes**: An undocumented code cannot be branched on correctly.

## Error Messages

- **Consistent error prefix**: When several tools run together, callers, pipelines, and CI logs can identify which command emitted each diagnostic line.
- **Usage error hint**: The user who made a syntax error is shown where to find the correct syntax immediately.

## CLI Configuration Precedence

- **Strict source precedence**: More temporary and more local settings override more permanent ones predictably, so a one-off command-line option always beats a configured default.
- **Consistent environment variable names**: An application prefix avoids collisions with other tools' variables in the same process environment, and upper snake case stays portable across POSIX and Windows shells. Established cross-tool conventions keep their names because users already set them for every tool.

## Compatibility

- **Replace renames cleanly**: A rename breaks the scripts that call the old name, so it is avoided; when it is unavoidable, compatibility aliases for published options would inflate tests and clutter help indefinitely, so the break is accepted once instead.
- **Machine-readable stability contract**: Scripts that parse output need a stable structure; promising stability only for explicit structured formats leaves human-oriented text free to improve.
