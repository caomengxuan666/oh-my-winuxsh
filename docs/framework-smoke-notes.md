# Framework Smoke Notes

Status: living runtime QA notes for the directory-first framework.

## Current Smoke Command

Run with the selected installed Niubash binary:

```sh
niubash tools/smoke_framework.niu C:/path/to/oh-my-niu
```

The smoke currently verifies:

- default framework load: `prompt-core git`;
- prompt API functions: `niubash_prompt_render_left` and
  `niubash_prompt_git_info`;
- all official theme plugins: `minimal`, `classic`, `pure`, `compact`,
  `cyberpunk`, `forest`, and `ocean`;
- Git prompt snapshot contract: `prompt-core` sets `NIU_PROMPT_GIT`, and
  `niubash_prompt_git_info` reads that snapshot;
- devtool plugin aliases/functions from `git`, `docker`, `kubectl`, and `npm`;
- lifecycle hook execution through the `dotenv` plugin;
- the plugin loader: a plugin named twice loads once, an unknown name is
  reported on stderr;
- the hook pipeline in `lib/hooks.niu`, driven the way a prompt drives it:
  one dispatcher and one arm entry on `PROMPT_COMMAND` after every reload,
  no `preexec` before the first prompt, `$_` preserved across the DEBUG
  trap, one `preexec` per command line, `postcmd` once per line with its
  status, `$?` handed to every `precmd` hook, missing hooks skipped,
  `PROMPT_COMMAND` entries (including a traced function they call, and a
  re-run after an empty line) and `bind -x` widgets never reaching
  `preexec`, and period hooks once per interval;
- `prompt-core`: git detection anywhere in the line or in the
  alias-expanded first command, and segment data (a directory name with
  `$(...)`, backticks, `${...}`, `&`, a backslash) rendered verbatim by
  `${PS1@P}`;
- interactive sessions (oh-my-niu#19): `-i` children of the running
  binary (`$BASH`, or `NIU_SMOKE_SHELL`) with a throwaway `HOME` and
  `HISTFILE`, once with the framework alone and once with a deferred
  installer shaped like bash-preexec's, must print exactly the expected
  hook transcript, and a hostile directory name must appear verbatim in
  the real prompt.

Host-side (Niubash) test coverage of this bundle on current master is
limited to the prompt segment contract: `prompt_segments.rs` pins the
segment ids and presets mirrored in `prompts/segments.toml` and
resolves this repository's file in a test. The wider host-side
regression list that used to be tracked here (bundle inventory
loading, directory plugins replacing packs, host prompt sync consuming
`NIU_PROMPT_*` and `NIU_PROMPT_GIT`, enablement gating host aliases and
completions) covered the retired built-in plugin stack (niubash#145)
and no longer exists on the host; the framework-side equivalents are
covered by the smoke above.

## Runtime Findings

- Prompt rendering must be lazy. The prompt renderer should only evaluate
  segments present in the active template. Eagerly evaluating every registered
  segment caused unused `{time}` to spawn `date` and leak visible output on the
  installed Niubash build.
- Git prompt helpers should avoid fragile redirection inside command
  substitution on the installed Niubash build. The current helper captures Git
  branch/status without putting `2>/dev/null` inside the captured branch
  command.
- Smoke scripts should prefer stable native paths such as `C:/tmp` for temp
  files. The installed build exposes a `/c/Users/.../Temp` value for `TMPDIR`
  that can fail during redirected writes.
- The host expands `PS1` like bash with `promptvars` on: backslash escapes
  are decoded, then `$(...)`, backticks and `${...}` run. On Windows the
  shell reports euid 0, so `\$` decodes to `#`; a literal `$` has to be
  written `\\$`.
- Niubash 1.5.2 parameter-expansion patterns never match a backtick:
  with a backtick as the pattern (escaped, quoted from a variable, or in
  a bracket expression), `${v//PAT/x}`, `${v#*PAT}` and `${v%%PAT*}` all
  leave the value unchanged, while `case` patterns match it. Code that
  has to find backticks must use `case`, and a loop that strips up to a
  backtick with `#`/`%` never terminates.
- `$(trap -p DEBUG)` reports the parent shell's trap, and `BASH_COMMAND`
  stays the interrupted command in functions the DEBUG trap calls, as in
  GNU bash.

## Next Smoke Gates

- Expand prompt snapshot smoke coverage for chpwd invalidation through
  the framework's own precmd dispatch (git-command invalidation through
  `preexec` is covered).
- Add richer prompt API renderer tests once host prompt rendering can call
  plugin segment/provider functions directly instead of only consuming exported
  template variables.
- Add bridge-plugin tests when keybinding and command-not-found host APIs can
  consume directory plugin identity directly.
