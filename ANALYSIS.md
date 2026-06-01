# JJ Aliases — Analysis & Reference

8 community sources + 3 model reviews compiled. 145+ aliases across 20 categories. May 2026.

---

## Rating Legend

| Stars | Meaning | When |
|-------|---------|------|
| ★★★★★ | Essential | Daily driver. Every jj user want this. |
| ★★★★☆ | Very useful | Frequent use. Worth memorizing. |
| ★★★☆☆ | Nice-to-have | Situational. Keep in config for rainy day. |
| ★★☆☆☆ | Niche | Rare workflow. Keep only if match your pattern. |
| ★☆☆☆☆ | Trivial | Just saves 2 keystrokes. Skip unless completist. |

---

## External Dependencies

| Tool | Ubuntu/Docker | Windows | Aliases affected |
|------|--------------|---------|------------------|
| **bash** | Built-in | Git Bash / WSL | pull, smart-push, merge-branch, up, upp, gff, f, fw, fa, faw, default, wa, wff, ignore, colocate |
| **fzf** | `apt install fzf` | `scoop install fzf` / `choco install fzf` | eo, eos, wo, btrack, buntrack, bforget |
| **gh** (GitHub CLI) | `apt install gh` | `scoop install gh` / `choco install gh` | pr, pr-full, prw, fw, faw, builds, watch |
| **difftastic** | `apt install difftastic` | `scoop install difftastic` | difft |
| **delta** | `apt install git-delta` | `scoop install delta` | (ui.pager only, no alias) |
| **awk** | Built-in | Git Bash / WSL | branch-name, builds, watch, pull (Ubuntu) |
| **coreutils** (cut, sort, uniq) | Built-in | Git Bash / WSL | pull, btrack, buntrack, bforget (Ubuntu) |
| **PowerShell** | N/A | Built-in (Windows) | All util.exec aliases in Windows config |

**Key insight:** On Windows, 40+ aliases need bash. Solution: install Git Bash (comes with git) or use WSL. Windows PowerShell config ships separate — all util.exec rewritten in pwsh.

---

## SECTION 1: Log & Status (14 aliases)

### ★★★★★ Essential

**`l`** = `log`
Shortest possible log invocation. Daily.

**`lr <revset>`** = `log -r <revset>`
Ad-hoc revision exploration. Core workflow.

**`s`** = `status`
What changed in working copy. First command after `jj`.

**`sf`** = `log -r @` (with file summary)
Status + file list. `jj sf` = see current change + touched files.

### ★★★★☆ Very Useful

**`lg`** = `log -r all()`
Full DAG archaeology. Find old commits.

**`w`** = `show`
Inspect single commit. Equivalent `git show`.

**`ws`** = `show --stat`
Show with file stats.

**`o` / `oneline`** = one-line log (no graph)
Dense commit list. Good for piping / scripting.

**`gr`** = log un-described commits from @ backward
"Git reflog" view. See auto-snapshot working copies. Core jj pattern.

**`last`** = show most recent non-empty commit (uses `last(1)` revset-alias based on `latest()`)
"What did I just do?" after working copy auto-snapshots. **Note:** was originally `show -r last` which referenced an undefined revset; now fixed with `last(n)` revset-alias.

**`log-stack`** = `log -r stack()`
Your branch only. Clean view of current work.

**`long`** = detailed log with full messages + stats
Like `git log --stat`.

**`blame` / `credit`** = `file annotate`
Who changed what line when. Like `git blame`.

**`stage`** = diff @-..@
"Staged" changes. Like `git diff --cached`.

**`mdiff`** = diff from main
"What will my PR change?" Quick summary.

### ★★★☆☆ Nice-to-have

**`oo`** = `oneline --limit 10`
Last 10 commits at a glance.

**`difft`** = `diff --tool difft`
Syntax-aware structural diffs. **Needs: difftastic.**

---

## SECTION 2: Navigation (8 aliases)

### ★★★★★ Essential

**`e`** = `edit`
Check out revision. Core movement.

**`..`** = `edit -r @-`
Go to parent. Muscle memory.

**`,,`** = `edit -r @+`
Go to child. Return from `..`.

### ★★★★☆ Very Useful

**`ep` / `en`** = prev/next sibling with edit
Walk stack up/down.

**`eh`** = `edit heads(@::)`
Jump to tip of current branch.

### ★★★☆☆ Nice-to-have

**`epc` / `enc`** = prev/next including conflicted
Only when conflicts exist in stack.

**`eo`** = fuzzy-select mutable head → edit
**Needs: fzf.** Interactive head picker.

**`eos`** = same as eo but for stash commits
**Needs: fzf.**

---

## SECTION 3: Bookmarks (20 aliases)

### ★★★★★ Essential

**`tug`** = move closest bookmark to closest pushable commit
THE iconic jj alias. Replaces manual "find bookmark, move it to where I am" dance. `closest_bookmark(@)` → `closest_pushable(@)`.

**`bl`** = `bookmark list`
List bookmarks. Core command.

### ★★★★☆ Very Useful

**`up`** = tug with optional argument
`jj up` = tug closest. `jj up mybookmark` = tug named bookmark.
**Needs: bash (Ubuntu) / pwsh (Windows).**

**`upp`** = up + push
"Save and send." **Needs: bash/pwsh.**

**`blr` / `blrw` / `blrb`** = bookmark list variants
List with revset filter / current branch / full branch.

**`bm` / `bmt` / `bmw`** = move bookmark variants
bm: interactive. bmt: move to trunk. bmw: closest_bookmark → closest_pushable (= tug, explicit).

**`bs` / `bsr` / `bst` / `bse`** = set bookmark variants
Create / set-to-rev / set-to-trunk / set-to-@.

**`bd` / `bf`** = delete / forget bookmark

**`bt` / `bu`** = track / untrack remote bookmarks

**`btrack` / `buntrack` / `bforget`** = fzf interactive bookmark picker
Fuzzy-find bookmark → track/untrack/forget. **Needs: fzf.**

### ★★★☆☆ Nice-to-have

**`br`** = rename bookmark
Rare — rename once per branch lifetime.

**`setmain`** = set main bookmark to @-
Situational: relocate trunk.

**`branch-name`** = print closest bookmark name (scripting)
**Needs: bash + awk.** Used in other aliases (merge-branch, builds).

---

## SECTION 4: Rebase (22 aliases)

### ★★★★★ Essential

**`r`** = `rebase`
Base command.

**`rb`** = `rebase --skip-emptied`
Default rebase variant. Auto-drops empties. Always use this.

**`rm` / `onmain`** = rebase onto main/trunk
"Put this on main." Core workflow after fetch.

**`rma` / `rebase-all`** = rebase all mutable heads onto trunk
After `git fetch`, move everything. Critical workflow step.

### ★★★★☆ Very Useful

**`evolve`** = rebase onto main, skip emptied
Like `onmain` but moves partial stack.

**`pullup`** = rebase stragglers onto main
Clean up commits orphaned from immutable ancestors after branch rewrite.

**`rbt` / `rbtw` / `rbte`** = rebase onto trunk variants
rbt: rebase -o trunk. rbtw: rebase current work onto trunk. rbte: rebase @ onto trunk.

**`rba` / `rbb` / `rbo`** = rebase flag wrappers
-A (all descendants), -B (branch), -o (onto destination).

**`rbs` / `rbse`** = rebase source variants
rbs: rebase -s (source). rbse: rebase -s @.

**`restack`** = rebase all mutable roots onto trunk
"The lint picker" — clean your branch structure.

---

## SECTION 5: Commit / Describe / Squash (18 aliases)

### ★★★★★ Essential

**`ci` / `cm` / `cim`** = commit variants
ci: interactive. cm: with message. cim: both. Core workflow.

**`de` / `dem`** = describe (set commit message)
jj's `git commit --amend` for messages. Essential.

**`amend`** = `squash`
Squash working-copy into parent. Like `git commit --amend --all`. Most-typed alias.

**`sq` / `sqa`** = squash variants
sq: interactive. sqa: non-interactive.

### ★★★★☆ Very Useful

**`c`** = plain commit (no interactive)

**`dp`** = describe parent
Quick message fix on previous commit.

**`sqf` / `sqaf`** = squash -f (from)
Move entire change into parent. Collapse direction.

**`sqr`** = squash into specific revision

**`sqt` / `sqat`** = squash -t (into target)
Opposite direction of -f.

### ★★★☆☆ Nice-to-have

**`collapse`** = squash entire stack into branch start (uses `branch_start(x)` revset-alias)
"Flatten this branch into one commit." Rare but satisfying. **Note:** `branch_start()` was undefined in original configs; now defined as `roots(branch_from(x))`.

---

## SECTION 6: Split (3 aliases)

### ★★★★★ Essential

**`sp`** = `split`
jj's superpower vs git. Split one change into multiple.

### ★★★★☆ Very Useful

**`spr`** = split by revision

### ★★★☆☆ Nice-to-have

**`spp`** = split in parallel mode
Large changes with independent file sets.

---

## SECTION 7: New (12 aliases)

### ★★★★★ Essential

**`n`** = `new`
Create child change. Core.

**`nm`** = new with message

**`nb` / `nbe`** = new BEFORE current (-B)
Insert commit into stack. Essential for inserting fixup.

### ★★★★☆ Very Useful

**`nt` / `ntm`** = new off trunk
Start fresh branch from main.

**`nh` / `nhm`** = new after heads of current branch
Extend branch.

**`nc`** = new before @, no-edit
Quick insertion without editor.

**`plan`** = new at branch head with message
"What's next?"

**`merge-branch`** = create merge commit from named branch
**Needs: bash + awk.** Auto-generates "Merge branch X into Y" message.

---

## SECTION 8: Abandon / Restore / Duplicate (10 aliases)

### ★★★★★ Essential

**`ad`** = `abandon`
Like `git reset --hard` + drop, but safer (jj undo works).

### ★★★★☆ Very Useful

**`adb`** = abandon, keep bookmarks
**`adk`** = abandon, keep bookmarks, restore descendants
"I want this commit gone but keep everything after."

**`show-empty`** = list empty mutable commits
**`clear-empty`** = abandon all empty mutable commits
One-command cleanup.

**`re` / `rei`** = restore from revision / interactive restore
Like `git checkout -- <file>`.

### ★★★☆☆ Nice-to-have

**`du`** = duplicate change
"Let me try a different approach." Rare.

---

## SECTION 9: Git Integration (30 aliases)

### ★★★★★ Essential

**`clone`** = `git clone` via jj
**`cl`** = clone with --colocate (most people want this)

**`init` / `ig` / `gi`** = init jj in existing git repo
THE way to start using jj.

**`sync` / `fo`** = fetch all remotes
**`gf`** = fetch default remote

**`pull` / `f`** = smart pull (fetch + rebase onto trunk/closest bookmark)
Full pull workflow. **Needs: bash (Ubuntu) / pwsh (Windows).**

**`push` / `gp` / `ps`** = git push

### ★★★★☆ Very Useful

**`clg`** = clone from GitHub (HTTPS)
`jj clg user/repo`. **Needs: bash/pwsh.**

**`clgp`** = clone from GitHub (SSH)
**Needs: bash/pwsh.**

**`fw`** = watch PR checks → pull when green
**Needs: gh.** "Wait for CI then update."

**`fa`** = fetch all + rebase all
**`faw`** = watch PR checks → fetch+rebase all
**Needs: gh.**

**`psa`** = push all branches
**`psb`** = push specific bookmark
**`psc`** = push by change
**`pscw` / `pscb` / `psca`** = push branch variants (psca uses `visible_heads()` only — `private()` not a built-in revset)

**`smart-push`** = tug → push → auto-track
Full push workflow. **Needs: bash/pwsh.**

### ★★★☆☆ Nice-to-have

**`psd`** = push deleted bookmarks
Clean remote after local delete.

**`cl-push`** = push @- for PRs
Specific workflow: push reviewed commit.

---

## SECTION 10: Pull Requests (6 aliases)

### ★★★★★ Essential (for GitHub users)

**`pr`** = create PR from current branch
**Needs: gh.** Essential GitHub workflow.

### ★★★★☆ Very Useful

**`pr-full`** = push full branch + PR
**`prw`** = push working branch + PR
**Needs: gh.**

**`builds`** = watch GitHub Actions checks
**`watch`** = watch required checks only
"Are we green yet?" **Needs: gh.**

---

## SECTION 11: Evolog (3 aliases)

### ★★★★☆ Very Useful

**`el`** = `evolog`
See how change evolved through rebase/squash/etc.

**`ew`** = evolog with patch
Verify nothing lost after rebase.

### ★★★☆☆ Nice-to-have

**`ewr <revset>`** = evolog with patch for specific revision

---

## SECTION 12: Operations (5 aliases)

### ★★★★★ Essential

**`u`** = `undo`
jj's undo is a superpower. Always safe. Use constantly.

### ★★★★☆ Very Useful

**`ol`** = operation log
See undo/redo history.

**`or`** = restore to operation
Go back in time to specific operation.

### ★★★☆☆ Nice-to-have

**`ow` / `owp`** = show operation details / with patch

---

## SECTION 13: Files (6 aliases)

### ★★★★☆ Very Useful

**`fn` / `fnr`** = file annotate (blame) / at revision
**`ft` / `fu`** = file track / untrack
**`ls-files`** = list changed files in current change

---

## SECTION 14: Workspace (8 aliases)

### ★★★★☆ Very Useful

**`wl`** = list workspaces
**`wt`** = workspace root
**`wa <name>`** = add workspace
**`wf`** = forget workspace
**`wff <name>`** = forget + delete dir. **Dangerous — deletes files.**
**`wo`** = fuzzy-switch workspace. **Needs: fzf.**

### ★★★☆☆ Nice-to-have

**`wr`** = rename workspace

---

## SECTION 15: Config (4 aliases)

### ★★★★☆ Very Useful

**`configure`** = edit repo-specific config
**`cg <key>`** = get config value
**`cs <key> <value>`** = set user-level config
**`csr <key> <value>`** = set repo-level config

---

## SECTION 16: Tags (4 aliases)

### ★★★★☆ Very Useful

**`tl`** = list tags
**`ts`** = set tag (allow-move)
**`tsr`** = set tag at revision
**`td`** = delete tag

---

## SECTION 17: Absorb (2 aliases)

### ★★★★★ Essential

**`ab`** = `absorb`
Auto-distribute line changes to appropriate ancestor commits. Magic.

### ★★★★☆ Very Useful

**`abf <rev>`** = absorb from specific revision

---

## SECTION 18: Bisect (1 alias)

### ★★★☆☆ Nice-to-have

**`bir <script>`** = bisect run with test script
Debugging regressions. Situational.

---

## SECTION 19: Misc (3 aliases)

### ★★★★☆ Very Useful

**`default`** = custom default command (status + stack log)
Nice splash screen when you type `jj` bare.
**Needs: bash (Ubuntu) / pwsh (Windows).**

### ★★★☆☆ Nice-to-have

**`ignore <pattern>`** = add to auto-track ignore list
**Needs: bash/pwsh.**

---

## Quick-Start: Top 15 Must-Have Aliases

Copy these first. All zero deps unless marked.

```
l, lr, s, sf, w                  # log & status
e, .., ,,                         # navigation
tug, bl                           # bookmarks
r, rb, rm                         # rebase
ci, cm, de                        # commit & describe
amend, sq                         # squash
sp                                # split
n, nb                             # new
ad                                # abandon
u                                 # undo
ab                                # absorb
pr                      # needs: gh (github users only)
```

## Windows-Specific Notes

1. **40+ aliases need shell** (`util.exec`). Ubuntu config uses bash. Windows config uses PowerShell.
2. **If you have WSL:** Use Ubuntu config as-is inside WSL. If repo lives on Windows filesystem (e.g., under WSL), jj works fine.
3. **If you use Git Bash:** Can use Ubuntu config. All coreutils (cut, sort, uniq, awk) included. Set `util.exec` to `bash` — Git Bash's bash.exe is on PATH.
4. **If you use PowerShell only:** Use `config-windows-powershell.toml`. All util.exec rewritten in pwsh.
5. **fzf on Windows:** Install via `scoop install fzf` or `choco install fzf`. Works same.
6. **gh on Windows:** Install via `scoop install gh` or `choco install gh`. `gh auth login` after install.
7. **difftastic on Windows:** `scoop install difftastic` or `cargo install difftastic`.

## SECTION 20: Gaps Found by Other Models (15 additions)

Three other models reviewed same sources. Found these missing aliases:

### ★★★★★ Essential

**`rbi`** = `rebase -i`
Interactive rebase. Edit/squash/reorder commits in your stack. jj's interactive rebase is powerful — use this. **No deps.** Not in our original compilation.

**`unstage`** = `restore --to=@-`
Reset working-copy changes back to parent. Like `git reset` / `git checkout -- .`. Critical safety valve. **No deps.** Not in original.

**`uncommit`** — **REMOVED in 0.41.0 review.** `jj unsquash` does not exist. Use `jj undo` to reverse a squash, or `jj squash --from @- --into @` to move changes back.

**`res`** = `resolve`
Mark conflicted file as resolved. Essential after manually fixing merge conflicts. **No deps.** Not in original.

### ★★★★☆ Very Useful

**`la`** = `log -r ::@`
Log ancestors of @. "How did I get here?" Different from `log-stack` (which includes full branch context). **No deps.**

**`ld`** = `log -r @::`
Log descendants of @. "What comes after this commit?" **No deps.**

**`ds` / `diffstat`** = `diff --summary` / `diff --stat`
Quick file-change overview. `ds` = summary. `diffstat` = stat format. **No deps.**

**`root`** = `log -r root()` (with template)
Show root commit hash. Rarely needed but nice when you do. **No deps.**

**`wc`** = `log -r @` (current commit info)
"Where am I?" Quick current-commit inspection. **No deps.**

**`push-current`** = `git push -b @`
Push current working-copy as a remote bookmark. Creates bookmark on-the-fly. Different from `psc` (push by change). **No deps.**

**`lt`** = `log -r tracked_remote_bookmarks()`
Log only tracked remote bookmarks. Useful in multi-branch repos. **No deps.** (Fixed: `tracked_bookmarks()` is not a valid revset in jj 0.41.0; renamed to `tracked_remote_bookmarks()`)

**`gl`** = `git log`
Raw git log fallback. Escape hatch when you need git-native output. **No deps beyond git.**

**`sync` (alt)** = fetch + rebase mine() onto main
Alternative sync: `jj git fetch && jj rebase -r 'mine() ~ roots(mine())' -d main`. More aggressive than our `pull`. **Needs: bash.**

### ★★★☆☆ Nice-to-have

**`fz`** = fuzzy commit search via fzf
Fuzzy-find commits by message. Interactive commit picker. **Needs: fzf.** Can also be shell alias in .bashrc instead.

**`ll`** = `log -r stack(@, 5)`
Deeper stack view (5 parents of context). When `l` isn't enough depth. **No deps.**

---

## Naming Conflicts to Watch

| Alias | Meaning in our compilation | Meaning in other models | Recommendation |
|-------|---------------------------|------------------------|----------------|
| `n` | `new` (create child change) | `next` (move to next child) | Keep `n` = `new`. It's more common. Use `en` for next-edit. |
| `ll` | Not used | Deep stack log (5 parents) | Available — add it. |
| `co` | Not used | `new` (like checkout) | Skip. `n` already covers this. |
| `p` | Not used | `prev` (move to parent) | Skip. `..` and `ep` cover navigation. |
| `sh` | Not used | `show` | Skip. We use `w` for show (shorter). |

---

## Source Credits

| Source | Author | Focus |
|--------|--------|-------|
| [dstanek gist](https://gist.github.com/dstanek/57eea5fac15876a57990a3681dd82046) | dstanek | Clean, well-commented general config |
| [wincent dotfiles](https://github.com/wincent/wincent) | wincent | tug variants, gr/oneline, custom templates |
| [pksunkara gist](https://gist.github.com/pksunkara/622bc04242d402c4e43c7328234fd01c) | pksunkara | Massive alias collection (most comprehensive) |
| [andre.arko.net](https://andre.arko.net/2025/10/15/jj-part-4-configuration/) | André Arko | tug, pull, push, pr — full workflow aliases |
| [zerowidth dotfiles](https://github.com/zerowidth/dotfiles) | Nathan Witmer | tug, up, ff, builds, merge-branch, colocate |
| [mhpark.me](https://mhpark.me/posts/jj-aliases/) | MH Park | fzf-based bookmark tracking/untracking/forgetting |
| [lysator list](https://www.lysator.liu.se/~axl/jj-aliases/) | Community | Curated alias voting/directory |
| [jj#2425](https://github.com/jj-vcs/jj/discussions/2425) | necauqua | Original tug definition |
| DeepSeek, Gemini, Qwen reviews | AI models | Cross-validation, gap analysis |
