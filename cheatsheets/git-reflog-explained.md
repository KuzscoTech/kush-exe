Cheat sheet for the video [git reflog explained: Get Back Commits After reset --hard](https://www.youtube.com/watch?v=5A9bCU64j20) · [read the full page](https://kuzscotech.github.io/kush-exe/git-reflog-explained/)

## Get lost commits back after a hard reset

```
git reset --hard HEAD~2
git reflog
git branch rescue HEAD@{1}
git log --oneline rescue
```

- `git reflog` lists the reset as `HEAD@{0}` and the old tip as `HEAD@{1}`.
- `HEAD@{n}` means where HEAD was n moves ago.
- A new branch at the lost commit makes the lost commits reachable again.

## After a bad rebase

- Use the branch's own reflog, not HEAD's: `feature@{1}` is the tip before the rebase.

## How long entries last (defaults)

| Setting | Default | Applies to |
| --- | --- | --- |
| `gc.reflogExpire` | 90 days | entries reachable from the current tip |
| `gc.reflogExpireUnreachable` | 30 days | entries not reachable from the current tip, such as commits reset away or replaced by a rebase |

- Expiry runs inside git gc, which common commands can start on their own, so rescue early.
- Both settings accept `now` and `never`.

## What the reflog cannot do

- It is strictly local: other copies do not share it, and a fresh clone's reflog holds one entry, the clone.
- Bare repositories, the kind used as remotes, keep no reflog by default.
- It only knows commits. `git reset --hard` overwrites files and clears the staging area, so uncommitted edits have nothing to point back to.

## Staged but never committed

```
git fsck --lost-found
```

- Writes dangling blobs into `.git/lost-found/other/`, under their hashes without filenames.
- Often works for staged content. Unstaged edits cannot be recovered this way.

## Last resort when the reflog is gone

```
git fsck --full
```

- Lists dangling commits. Put a new branch on one to recover it, as long as gc has not pruned it.

## Before an agent runs reset or anything that overwrites files

```
git commit -am "wip"
```

- A messy work-in-progress commit still counts.
- Never let an agent run `git reflog expire --expire-unreachable=now --all` followed by `git gc --prune=now` unreviewed: in our test that destroyed the reset-away commit for good.
