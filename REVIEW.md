# JJ Aliases Review — jj 0.41.0 Verification

Reviewed against `jj 0.41.0` help output. Both configs + ANALYSIS.md checked via live testing in a jj repo.

---

## CRITICAL BUGS (1) — FIXED ✅

### `uncommit = ['unsquash']` — BOTH configs — FIXED

- `jj unsquash` does not exist in 0.41.0. Verified: `error: unrecognized subcommand 'unsquash'`
- ANALYSIS.md says "like `git reset HEAD~1 --soft`"
- **Fix applied:** Removed the alias. Comment added: use `jj undo` to reverse a squash, or `jj squash --from @- --into @` to move changes back.

---

## BUGS (3) — ALL FIXED ✅

### `last = ['show', '-r', 'last']` — BOTH configs — FIXED

- `last` was not a valid revset keyword. Not defined in `[revset-aliases]`. Would error unless a commit with change ID prefix "last" existed.
- **Fix applied:** Added revset aliases `'last(n)' = 'latest(mutable() & ~description(exact:""), n)'` and `'last()' = 'last(1)'`. Changed alias to `last = ['show', '-r', 'last(1)']`.

### `eo`/`eos` fzf pipeline — BOTH configs — FIXED

- Original: `cut -d" " -f1` on `builtin_log_compact` output fragile. First field could be graph chars (`○`, `◆`, `@`) not commit ID.
- **Fix applied:** Changed to `--no-graph -T "change_id.short() ++ \" \" ++ description.first_line()"` which guarantees the change ID is the first space-delimited field. Simpler and reliable.

### `tracked_bookmarks()` doesn't exist — BOTH configs — FIXED

- `lt = ['log', '-r', 'tracked_bookmarks()']` failed. `tracked_bookmarks` is not a built-in revset function in jj 0.41.0. Correct function: `tracked_remote_bookmarks()`.
- Live test confirmed: `Error: Failed to parse revset: Function 'tracked_bookmarks' doesn't exist`
- **Fix applied:** Changed to `tracked_remote_bookmarks()`.

---

## NEW BUGS FOUND & FIXED (2)

### `branch_start()` doesn't exist — BOTH configs — FIXED

- `collapse = ['squash', '-f', 'branch_start(@)+::@', '-t', 'branch_start(@)']` referenced undefined revset function `branch_start`.
- Live test confirmed: `Error: Failed to parse revset: Function 'branch_start' doesn't exist`
- **Fix applied:** Added `'branch_start(x)' = 'roots(branch_from(x))'` to revset-aliases. This computes the first commit in a branch (root of the mutable portion).

### `~private()` doesn't exist — BOTH configs — FIXED

- `psca = ['git', 'push', '--change', 'visible_heads() & ~private()']` used `private()` which is not a built-in revset in jj 0.41.0.
- Live test confirmed: `Error: Failed to parse revset: Function 'private' doesn't exist`
- **Fix applied:** Simplified to `visible_heads()` with a comment noting users can add `& ~private()` if they define a `private()` revset-alias.

---

## MINOR ISSUES (3) — UNCHANGED

### `wa` workspace add — Ubuntu config

```toml
wa = ['util', 'exec', '--', 'bash', '-c', 'jj workspace add --name $0 $(jj wt default).$0']
```

- `$0` with `bash -c` correct (first positional after script string)
- But `jj wt default` returns workspace root path — appending `.$0` creates e.g. `/repo/.myname` (hidden dir). Intentional?

### `clg`/`clgp` — Ubuntu config

```toml
clg = ['util', 'exec', '--', 'bash', '-c', 'jj cl "https://github.com/$0"']
```

- `$0` correct here (bash -c sets $0 to first arg after script)
- No validation if arg missing → `jj cl "https://github.com/"` silent fail

### `sf` template — BOTH configs

```toml
sf = ['log', '-r', '@', '-G', '-T', 'if(empty, "", diff.summary() ++ "\n")']
```

- Works but shows nothing for empty commits. Might confuse users expecting output.

---

## POWERSHELL NOTE — NOT FIXED (needs Windows testing)

### `pull` alias `$LASTEXITCODE` issue — Windows config

```powershell
$exists = jj log -n1 -r $closest 2>$null; if ($LASTEXITCODE -eq 0) { ... }
```

- `$LASTEXITCODE` captures exit code of the last *native* command, but PowerShell pipelines can reset it unexpectedly. Needs live Windows testing.
- Left as-is — cannot verify on Linux.

---

## VERIFIED CORRECT

| Category | Count | Status |
|----------|-------|--------|
| Log/Status | 16 | ✅ all flags valid |
| Navigation | 8 | ✅ `--edit`, `--conflict` confirmed |
| Bookmarks | 20 | ✅ `--from`, `--to`, `--allow-backwards`, `--allow-move` confirmed |
| Rebase | 15 | ✅ `--skip-emptied`, `-s`, `-b`, `-r`, `-o` confirmed |
| Commit/Squash | 14 | ✅ `-i`, `-f`, `-t` confirmed |
| Split | 3 | ✅ `--parallel` confirmed |
| New | 9 | ✅ `-B`, `--no-edit`, `-m` confirmed |
| Abandon/Restore | 8 | ✅ `--retain-bookmarks`, `--restore-descendants` confirmed |
| Git Integration | 20 | ✅ `--colocate`, `--all-remotes`, `--change`, `--bookmark`, `--deleted` confirmed |
| Evolog | 3 | ✅ `--patch` confirmed |
| Operations | 5 | ✅ `op log`, `op restore`, `op show` confirmed |
| Files | 5 | ✅ `file annotate`, `track`, `untrack` confirmed |
| Workspace | 6 | ✅ `--name`, `list`, `forget`, `rename`, `root` confirmed |
| Config | 4 | ✅ `edit --repo`, `get`, `set`, `set --repo` confirmed |
| Tags | 4 | ✅ `set --allow-move`, `delete` confirmed |
| Absorb | 2 | ✅ `--from` confirmed |
| Bisect | 1 | ✅ `run` confirmed |
| Misc | 4 | ✅ |

---

## CROSS-PLATFORM NOTES

| Item | Ubuntu Docker | PowerShell Windows |
|------|--------------|-------------------|
| Shell aliases | `bash -c` with `$0`/`$1` | `powershell -Command` with `$args[0]` |
| fzf | `apt install fzf` | `scoop install fzf` |
| gh | `apt install gh` | `scoop install gh` |
| Missing aliases | None | `merge-branch` + `branch-name` now present in both |
| Shell arg passing | `$0` = first arg (correct) | `$args[0]` = first arg (correct) |
| fzf parsing | Uses `--no-graph -T "change_id.short() ..."` (fixed) | Uses `--no-graph -T ''change_id.short() ...''` (fixed) |
| `$LASTEXITCODE` | N/A | Potentially unreliable in `pull` alias — needs Windows test |

---

## SUMMARY

- **145+ aliases total** — 140+ verified correct against jj 0.41.0 (live tested)
- **1 critical FIXED:** `unsquash` dead command → removed `uncommit` alias
- **2 bugs FIXED:** `last` revset undefined → added `last(n)`/`last()` revset-aliases; `tracked_bookmarks()` → `tracked_remote_bookmarks()`
- **1 fragility FIXED:** fzf `cut -d" " -f1` on graph output → `--no-graph -T "change_id.short() ..."`
- **2 new bugs FIXED:** `branch_start()` undefined → added `branch_start(x)` revset-alias; `~private()` undefined → simplified to `visible_heads()`
- **1 PS issue deferred:** `$LASTEXITCODE` in `pull` — needs Windows testing
- **Config quality:** Both TOML files structurally valid. All revset-aliases live-tested against jj 0.41.0.