---
name: linux-shell
description: >-
  Write and run Linux shell work safely and like a professional on Arch Linux.
  Reliable bash scripting (strict mode, quoting, traps), safe handling of files and
  destructive commands, pipes and text processing, process and service management
  (systemd), and permissions. Use for any shell scripting, one-liners, automation,
  or "how do I do this on Arch" task. Protects against the common footguns that
  wreck a system.
---

# Linux shell, done safely

Practical shell work for an Arch Linux power user. The goal is scripts that fail
loudly instead of silently corrupting things, and commands that do not delete the
wrong thing. Explain destructive commands before running them, and never run `rm`,
`dd`, `mkfs`, or a redirect over a real file without being sure of the target.

## Bash script skeleton (use this every time)

```bash
#!/usr/bin/env bash
set -Eeuo pipefail            # -e exit on error, -u error on unset var,
                             # -o pipefail catch errors in pipes, -E traps in functions
IFS=$'\n\t'                   # safer word splitting
trap 'echo "error on line $LINENO" >&2' ERR

main() {
  local target="${1:?usage: script <target>}"   # required arg or clean error
  ...
}
main "$@"
```

Why: without `set -e` a failed command is ignored and the script barrels on;
without `-u` a typo'd `$NAME` expands to empty and `rm -rf "$DIR/"` becomes
`rm -rf /`. The skeleton turns silent disasters into immediate exits.

## Quoting (the single biggest bug source)

Always double-quote expansions: `"$var"`, `"$@"`, `"${array[@]}"`. Unquoted `$var`
word-splits on spaces and glob-expands, so a filename with a space becomes two
arguments. Use `"$@"` (quoted) to pass all args through intact, never `$*`.

```bash
for f in *.log; do [ -e "$f" ] || continue; gzip -- "$f"; done   # handles "no match" + spaces
rm -- "$file"                 # -- stops a filename like "-rf" being read as a flag
```

## Destructive commands: guardrails

- `rm -rf`: print the target first, refuse empty/`/`. `[ -n "$dir" ] && [ "$dir" != "/" ] && rm -rf -- "$dir"`.
- Prefer `trash-put` (trash-cli) over `rm` for interactive cleanup so it is recoverable.
- `dd`, `mkfs`, `wipefs`, writing to `/dev/sd*` or `/dev/nvme*`: confirm the device
  with `lsblk` first; one wrong letter wipes a disk.
- Redirection `>` truncates immediately, before the command runs. Use `>>` to
  append; use `noclobber` (`set -o noclobber`) to refuse overwriting.
- Test a `find -delete` or `-exec rm` by running it with `-print` first.

## Text processing

```bash
grep -rn "pattern" .                 # recursive, line numbers (ripgrep `rg` is faster)
grep -c                              # count; -i ignore case; -v invert; -E regex
sed -n '10,20p' file                 # print a line range (read-only)
sed -i.bak 's/old/new/g' file        # in-place WITH a .bak backup (safe)
awk -F, '$3 > 100 {print $1}' f.csv  # field filtering
cut -d: -f1 /etc/passwd ; sort -u ; uniq -c ; wc -l
jq '.key[]' file.json                # structured JSON, not grep
xargs -r -0                          # -r skip empty input, -0 null-delimited (with find -print0)
```
Pipe pattern: `find . -name '*.tmp' -print0 | xargs -0 -r rm --`. The `-print0`/`-0`
pair survives filenames with spaces or newlines.

## Processes and systemd (Arch)

```bash
ps aux --sort=-%mem | head          ;  top ;  htop
kill -TERM <pid>   # polite ;  kill -KILL <pid>  # force, last resort
systemctl status/start/stop/restart/enable NAME
systemctl --user ...                 # user services (relevant on a Hyprland desktop)
journalctl -u NAME -b --no-pager     # logs for a unit, this boot
journalctl -p err -b                 # errors this boot
```

## Permissions

`chmod 600 secret` (owner rw only), `700` dir (owner only). Never `chmod -R 777`,
it makes everything world-writable. `chown user:group file`. Check with `ls -l`,
`namei -l path` to see where a permission breaks along a path. A key file
(`API_KEY.txt`, `.env`) should be `600`.

## Arch specifics

`pacman -Syu` update, `pacman -S pkg` install, `pacman -Qs` search installed,
`pacman -Rns pkg` remove with deps+config. AUR via `yay`/`paru`. `pipx` for Python
CLI tools so they do not pollute the system Python. Do not run `pacman` and an AUR
helper at once (lock contention).

## Habits

Dry-run first (`--dry-run`, `-n`, `echo` the command). Read before you delete.
`shellcheck script.sh` catches quoting and logic bugs before they run. Keep
secrets out of scripts and out of your shell history (`HISTCONTROL=ignorespace`,
then prefix sensitive commands with a space).
