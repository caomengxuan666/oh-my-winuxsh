# Plugin Directories

This directory is the framework-first plugin surface.

Each plugin should own its code and assets under one directory:

```text
plugins/name/
  name.plugin.niu
  plugin.toml
  functions/
  completions/
  themes/
```

The older `packs/`, `aliases/`, `completions/`, `prompts/`, and `themes/`
directories remain transitional bundle assets. New user-visible behavior should
start here first, then expose metadata through `plugin.toml` when packaging,
permission review, or managed updates need it.

## Lifecycle hooks

A plugin registers shell functions with the hook registry in
`lib/hooks.niu` (`niubash_add_<phase>_hook <function>`). Current Niubash
calls no plugin hooks itself; the entry point wires the phases onto the
prompt surface the host fires (`PROMPT_COMMAND` and the DEBUG trap):

| Phase | Runs | Hook sees |
| --- | --- | --- |
| `startup` | once, after every plugin loaded | — |
| `chpwd` | before a prompt, when `$PWD` changed | `NIU_OLDPWD`, `NIU_PWD` |
| `postcmd` | before a prompt, once per command line that ran | `$1` the line, `$?` its status |
| `precmd` | before every prompt | `$?` the last status (also `NIU_LAST_STATUS`) |
| `preexec` | once per typed command line, before it runs | `$1` the line as typed (also `NIU_PREEXEC_COMMAND`), `$2` its first simple command as the shell runs it, aliases expanded |
| `period` | before a prompt, every `NIU_PERIOD_SECONDS` (60) | — |

`preexec` follows zsh and bash-preexec: it never fires while the rc file
loads, for `PROMPT_COMMAND` entries, for `bind -x` widgets, or for the
later commands of a line, and the DEBUG trap leaves `$_` and `$?` as the
user's command set them. A
line that runs entirely inside a `( )` subshell does not reach the DEBUG
trap and gets no `preexec`. An existing DEBUG trap is never replaced; when
bash-preexec is loaded, the framework runs through its
`preexec_functions` instead. Every hook starts with `$?` set to the
status of the command that triggered the phase, and a registered name
that is not a function or command is skipped.
