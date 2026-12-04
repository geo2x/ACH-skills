---
name: secure-coding
description: >-
  Write code that does not introduce vulnerabilities. Covers input validation,
  injection (SQL, command, path traversal), secrets handling, safe deserialization,
  authentication and crypto choices, dependency hygiene, and secure defaults. Use
  when writing or reviewing any code that handles untrusted input, credentials,
  files, subprocesses, or network data. Prevents the bugs a security review would
  flag.
---

# Secure coding

Build software that holds up when the input is hostile. The user does security
work, so their own tools should model good practice. Apply these by default, not
only when asked.

## The core rule: never trust input

Validate and sanitize everything that crosses a trust boundary: user input, file
contents, network responses, environment, CLI args, filenames. Allowlist (accept
known-good) beats denylist (block known-bad). Validate type, length, range, and
format before use.

## Injection

- **SQL**: use parameterized queries / prepared statements. Never build SQL with
  string formatting. `cursor.execute("SELECT * FROM u WHERE id=%s", (uid,))`, never
  `f"... id={uid}"`.
- **Command**: avoid shelling out on user input. Use the array form and no shell:
  `subprocess.run([bin, arg], shell=False)`. Never `os.system(f"...{user}")` or
  `shell=True` with interpolated input. If you must, allowlist the binary and
  validate every argument.
- **Path traversal**: a user-supplied filename can be `../../etc/passwd`. Resolve
  and confine: `base = Path(root).resolve(); p = (base / name).resolve(); p.is_relative_to(base)` or reject. Never join user input straight onto a path.
- **Template / SSTI, XSS**: escape output for its context (HTML, JS, shell). Use the
  framework's auto-escaping; do not mark user input safe.

## Secrets

Never hardcode keys, passwords, or tokens in source. Read from environment or a
secrets manager. Keep `.env`, `*.key`, `API_KEY.txt` in `.gitignore`. Do not log
secrets or put them in error messages, URLs, or analytics. Before committing, scan
the diff (`git diff --cached | grep -iE 'secret|api[_-]?key|password|sk-ant|BEGIN.*PRIVATE'`). If a secret leaked, rotating it is the only real fix. This user's
Anthropic key lives only in local files and must never be committed or sent off-box.

## Deserialization and parsing

- Do not `pickle.loads`, `yaml.load` (use `yaml.safe_load`), or `eval`/`exec` on
  untrusted data. These execute arbitrary code.
- Set size and depth limits when parsing untrusted JSON/XML/archives. A 10 KB zip
  can expand to gigabytes (zip bomb); a deep JSON can exhaust the stack. Cap input
  size, nesting, and element counts. (AutoHound's JSON ingestor is exactly this
  case: a BloodHound export is untrusted input and needs size and shape guards.)
- Untrusted archives/files: extract into a fresh directory, validate paths inside
  (zip slip), never run an interpreter or build tool from inside the extracted dir.

## Crypto and auth

Use vetted libraries, never roll your own. Hash passwords with bcrypt / argon2 /
scrypt, never plain SHA. Use `secrets` for tokens, not `random`. Constant-time
compare for secrets (`hmac.compare_digest`). TLS for anything over the network;
verify certificates (do not disable verification to "make it work"). Prefer
AEAD ciphers (AES-GCM, ChaCha20-Poly1305) from a library like `cryptography`.

## Dependencies

Pin versions. Audit with `pip-audit` / `npm audit` / `cargo audit`. Watch for
typosquats on install. A malicious `json.py` or `requests.py` in the working
directory is imported before the real module, so run untrusted-adjacent scripts
with `python -I`. Review a new dependency before adding it; fewer deps is less
attack surface.

## Secure defaults

Fail closed (deny on error, do not fall through to allow). Least privilege (do not
run as root, do not request broad scopes). Do not leak internals in error messages
to users; log details server-side, return a generic message. Set timeouts on
network calls. Generate security-relevant events to an audit log.

## When reviewing

Trace untrusted input from entry to sink. Flag: string-built queries/commands,
`shell=True`, unparameterized SQL, broad `except: pass` hiding failures, missing
size limits, disabled TLS verification, secrets in code, `eval`/`pickle` on input.
Pair findings with the fix, not just the flaw.
