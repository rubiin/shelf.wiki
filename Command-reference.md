# Command reference


## shelf init

```text
shelf init [--shell bash|zsh]
```

Creates a new `config.toml`. Interactive mode asks which shell to use and confirms the target path. `--shell` skips the shell question, `--non-interactive` skips both, and both together write the file with no prompts at all.

If the config already exists, init prints a warning to stderr and does nothing. It never overwrites.

```sh
shelf init --shell bash --non-interactive
```

## shelf lock

```text
shelf lock [--update | --reinstall] [--concurrency N] [--force]
```

Installs every configured plugin, then writes two files, the runtime lock in the data directory and the revision manifest next to your config. This is the command to run after any config edit.

Modes:

- plain `shelf lock` installs what is missing and applies pinned revisions from the manifest. Existing installs are left alone.
- `--update` fetches current revisions and refreshes the manifest. Frozen plugins stay pinned.
- `--reinstall` re-clones everything from scratch, which is how you apply a new `depth` or `cloneopts` to an existing plugin.
- `--force` with `--update` or `--reinstall` also refreshes frozen plugins.

Installs run concurrently, 8 at a time by default. `--concurrency 1` serializes them, which is occasionally what a flaky server needs.

## shelf source

```text
shelf source [--relock | --update | --reinstall] [--concurrency N] [--force]
```

Prints the shell script for your current lock to stdout. This is the command that belongs in `.bashrc` or `.zshrc`:

```sh
eval "$(shelf source)"
```

With no flags it reads the existing lock, verifies it against the config fingerprint and the installed files, and renders. If the config, profile, shell, or installed files changed, it relocks on the spot. Flags force the issue:

- `--relock` regenerates the lock even when it looks valid.
- `--update` updates sources, rewrites the lock, and renders.
- `--reinstall` re-clones and rewrites the lock, then renders.

On the fast path `--verbose` prints `Unlocked <path>` so you can see it skipped the relock.

## shelf reload

```text
shelf reload
```

Prints `exec <shell>` to stdout. Evaluate it in the current shell after a config change:

```sh
eval "$(shelf reload)"
```

The `exec` replaces the shell and reruns your startup files, so the `eval "$(shelf source)"` line picks up new plugins without opening a new terminal.

## shelf update

```text
shelf update [--lock] [--concurrency N] [--force]
```

Fetches the latest revision of every non-frozen plugin. Without `--lock` it also prints the refreshed script to stdout, so plain `shelf update` both updates and reloads in one step. With `--lock` it writes the lock and stays quiet on stdout, which is what you want in a cron job or a dotfiles bootstrap.

## shelf path

Prints the resolved paths as `key=value` lines:

```text
config_dir=...
data_dir=...
config_file=...
lock_file=...
```

`lock_file` reflects the active profile, so `shelf --profile work path` shows `plugins.work.lock`.

## shelf status

Verifies the lock, then checks every git-backed plugin's checked-out commit against the locked revision in parallel. Output is one line per plugin:

```text
zsh-autosuggestions: ok
powerlevel10k: revision abc1234, want def5678
some-plugin: unable to read revision
```

Any non-`ok` line makes the command exit 2 with `error: installed plugins differ from the lockfile`. A stale lock fails earlier with `error: lockfile is stale or selected plugin files are missing`.

## shelf doctor

Checks the whole installation and prints a report:

```text
version:  shelf 1.2.3
shell:    /usr/bin/zsh
          zsh 5.9
config:   ok ~/.config/shelf/config.toml
git:      ok /usr/bin/git
lock:     ok ~/.local/share/shelf/plugins.lock

No problems found
```

The `git:` line only appears when the config has git-based plugins, and doctor then fails if `git` is missing from `PATH`. It also fails when the shell in the config is not installed. Run this first when something feels wrong.

## shelf clean

Removes installed sources that the config no longer references. Prints `removed: <path>` per entry, or `nothing to clean`. `lock`, `update`, and a relocking `source` prune the same way automatically, so you rarely need clean by hand. It is the right command after a big config edit or a profile rename.

## shelf list

Prints every plugin name from the config, one per line. Reads the config, not the lock, so it works before the first `shelf lock`.

## shelf info NAME

Reads the lock and reports one plugin:

```text
- source: "https://github.com/zsh-users/zsh-autosuggestions"
- rev: "a411ef3e09924c1d7d4f0a3e9d0b8b6f3d3e2b5a"
- files: "/home/you/.local/share/shelf/repos/github.com/zsh-users/zsh-autosuggestions/zsh-autosuggestions.plugin.zsh"
- size: "184K"
```

`rev` only appears for git sources, `size` only for plugins with an installed directory. Inline plugins have neither. Fails with `error: plugin "x" is not in the lock file` when the name is unknown or the lock is stale.

## shelf add NAME

Adds a plugin to `config.toml` while preserving comments and formatting around it.

Source flags, pick exactly one:

```text
--github owner/repo     --gist user/id        --gitlab owner/repo
--bitbucket team/repo   --codeberg owner/repo --git URL
--remote URL            --local PATH          --inline "shell code"
```

Selection and behavior flags:

```text
--dir SUBDIR            plugin subdirectory inside the source
--file FILE             one exact file to load instead of globbing
--use GLOB              load glob (repeatable)
--ignore GLOB           exclude glob (repeatable)
--apply NAME            template name (repeatable)
--build CMD             install-time command (repeatable)
--hooks key=value       hook (repeatable)
--profiles NAME         profile (repeatable)
--branch NAME | --tag NAME | --rev SHA
--proto https|git|ssh   forge protocol
--depth N               clone depth, 0 means full history
--cloneopts ARG         extra `git clone` argument (repeatable)
--optional              skip when the local path is missing
--frozen                never fetch updates for this plugin
```

Examples:

```sh
shelf add autosuggest --github zsh-users/zsh-autosuggestions --apply defer
shelf add private --github myorg/secret --proto ssh
shelf add theme --local ~/dotfiles/themes/mytheme
```

## shelf edit

Opens `config.toml` with `$SHELF_EDITOR`, then `$VISUAL`, then `$EDITOR`. The value is split with shell-word rules, so `SHELF_EDITOR="nvim --wait"` works and quoted paths survive. No editor configured is an error, not a silent no-op.

## shelf remove

```text
shelf remove NAME
shelf remove --interactive   # -i
```

Deletes one plugin table from the config, comments and unrelated TOML intact. `--interactive` opens a multi-select picker instead and cannot be combined with NAME or with `--non-interactive`. After removing, run `shelf lock` to drop the plugin from the lock and prune its install.

## shelf completion SHELL

Generates a completion script. SHELL is one of `bash`, `zsh`, `fish`, `powershell`.

```sh
shelf completion zsh > "${fpath[1]}/_shelf"
```

## shelf self-update

Downloads the latest release archive, verifies it against the published `checksums.txt`, and replaces the running binary atomically. Development builds refuse to update unless you pass `--force`. If a package manager installed shelf, the AUR, deb, rpm, or apk version, keep updating through it instead.

## shelf --version

Prints `shelf version <version>`.

