# Configuration reference


The config file is `config.toml` in the config directory. Top-level keys:

```toml
shell = "zsh"          # "zsh" (default) or "bash"

[env]                  # rendered before every plugin
ZSH_THEME = "robbyrussell"
plugins = "(git npm)"  # values are assignment right-hand sides

[templates]            # custom apply templates, see Templates
announce = "..."

[plugins.NAME]         # one table per plugin
```

`[env]` keys must be valid shell variable names. Values are pasted after `=`, so arrays are written as strings that already look like shell syntax.

## Sources

Each plugin sets exactly one of these. Two sources, or none, is an error that names the plugin.

| Key | Accepts | Installs to |
| --- | --- | --- |
| `github` | `owner/repository` | `.../shelf/repos/github.com/owner/repository` |
| `gist` | `user/id` | `.../shelf/repos/gist.github.com/...` |
| `gitlab` | `owner/repository` | `.../shelf/repos/gitlab.com/...` |
| `bitbucket` | `team/repository` | `.../shelf/repos/bitbucket.org/...` |
| `codeberg` | `owner/repository` | `.../shelf/repos/codeberg.org/...` |
| `git` | Git URL or local repo path | `.../shelf/repos/<host>/<owner>/<repo>` |
| `remote` | Absolute URL of one file | `.../shelf/downloads/<host>/<path>` |
| `local` | File or directory on disk | nothing, used in place |
| `inline` | Shell source in the TOML string | nothing, stored in the lock |

The forge keys clone over `https` by default. `proto = "ssh"` or `"git"` switches the transport, and `shelf add --proto ssh` writes the same field.

## Plugin fields

| Field | Type | Effect |
| --- | --- | --- |
| `use` | list of globs | Files to load, matched recursively against the plugin directory. Without it, the shell defaults below apply. |
| `ignore` | list of globs | Excluded from whatever `use` or the defaults selected. |
| `file` | path | Load this one file and nothing else. Fails the lock if the file is missing. |
| `dir` | path | Treat this subdirectory as the plugin root. |
| `apply` | list of template names | Defaults to `["source"]`. |
| `branch`, `tag`, `rev` | string | Git ref to check out. `rev` wins over `tag`, which wins over `branch`. |
| `proto` | `https`, `git`, `ssh` | Forge transport only. On a plain `git` or `remote` source it is rejected. |
| `depth` | int | Clone depth. Default `1`. `0` clones full history. |
| `cloneopts` | list of strings | Extra arguments passed to `git clone`. |
| `build` | list of strings | Each entry runs through `sh -c` in the plugin directory when the lock is built, before file selection, so pipes and redirection work. Needs a directory source, so `inline` and `remote` reject it. |
| `hooks` | table | `pre` and `post` shell code wrapped around the plugin's files. |
| `profiles` | list of strings | Load only under those profiles. No `profiles` key means always. |
| `optional` | bool | Only valid with `local`. Missing path is skipped instead of failing. |
| `frozen` | bool | Never fetched by `update`, `lock --update`, or `source --update`. |

Default file globs when `use` is absent:

```text
zsh:   <name>.plugin.zsh  <name>.zsh  <name>.sh  <name>.zsh-theme
       *.plugin.zsh  *.zsh  *.sh  *.zsh-theme

bash:  <name>.plugin.bash  <name>.plugin.sh  <name>.bash  <name>.sh
       *.plugin.bash  *.plugin.sh  *.bash  *.sh
```

`use` and `ignore` take doublestar globs relative to the plugin directory. `**` crosses directories. A typo in a pattern fails the lock even when no file would have matched, so a broken glob does not silently load nothing.

`depth` and `cloneopts` only affect fresh clones. Apply them to an installed plugin with `shelf lock --reinstall`. Both are recorded in the lock, so later reinstalls reproduce the same clone.

`build` runs on fresh install, update, reinstall, and a stale relock. Its output goes to stderr and `--quiet` hides it. A non-zero exit fails the lock. Because it runs before file selection, `use` can pick up files that `build` just generated.

## Profiles

```toml
[plugins.kubeconfig]
github = "example/kube-plugin"
profiles = ["work"]
```

```sh
shelf --profile work source      # or SHELF_PROFILE=work
```

Plugins without `profiles` load under every profile. A profile that matches nothing produces a warning on stderr and still loads the unprofiled plugins, which turns most typos into something you notice immediately.

Each profile gets its own lock file, `plugins.work.lock`, so switching profiles relocks once and then hits the fast path.

