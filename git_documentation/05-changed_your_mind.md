# Changed your mind?

## Reverting Changes

Add the unwanted comment to `hello.sh` then revert the change.

`git restore hello.sh`

## Staging and Cleaning

Add the unwanted comment to `hello.sh`, add the change and then revert it.

```bash
git add hello.sh
git restore --staged hello.sh
```

## Committing and Reverting

Add the unwanted changes again, stage and commit the changes, then revert to the original state.

```bash
git add hello.sh
git commit -m "unwanted but committed"
git revert HEAD # Revert the changes made by the most recent commit
```

## Tagging and Removing Commits

```bash
$ git tag oops        # tag the latest commit
$ git reset v1        # reset HEAD to point to the 'v1' tag
$ git log --oneline   # show logs for commits referenced by HEAD
7aa04fc (HEAD -> main, tag: v1) feat: hello now changes output based on command line arguments
3e274f5 (tag: v1-beta) Added comment
d455111 first commit
```

Running `git log` after resetting we can confirm that `HEAD` now points to the `v1` tag.

## Displaying Logs with Deleted Commits

```bash
$ git log --oneline --all       # --all displays logs for all refs in .git/refs
c26d974 (tag: oops) Revert "unwanted but committed"
bfe3654 unwanted but committed
7aa04fc (HEAD -> main, tag: v1) feat: hello now changes output based on command line arguments
3e274f5 (tag: v1-beta) Added comment
d455111 first commit
```

## Cleaning Unreferenced Commits

`git tag -d oops`

To clean unreferenced commits, we just need to remove the `oops` tag in order to drop the reference. I had tried the following commands:

```bash
git reflog expire --expire-unreachable=now --all
git gc --prune=now
```

as explained in this [SO answer](https://stackoverflow.com/a/4528593/2199657),
but it did not delete the `oops` tag which still held onto the reference to
the reverted commit.

```bash
$ git log --oneline --all
7aa04fc (HEAD -> main, tag: v1) feat: hello now changes output based on command line arguments
3e274f5 (tag: v1-beta) Added comment
d455111 first commit
```

## Author Information

Add author comment to hello.sh and commit the change.

```bash
git commit -am "Added author details."
```

Add author email to the file.

```bash
git commit --all --amend --no-edit
```

This adds all modified files and amends the most recent commit without editting the
commit message.
