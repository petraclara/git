# Conflicts, merging and rebasing

## Merge Main into Greet Branch

```bash
git switch greet
git merge -m "Merge branch 'main' into greet" main
```

Update `hello.sh` in the `main` branch with new content and commit the changes.

```bash
git switch main
git add lib/hello.sh
git commit -m "hello.sh now prompts for name"
```

Merge changes on `main` into `greet`.

```bash
git switch greet
git merge -m "Merge branch 'main' into greet" main
```

Resolve the conflict in `hello.sh` by accepting changes from the `main` branch.

```bash
git add lib/hello.sh
git commit -m "Merge branch 'main' into greet"
```

## Rebasing Greet Branch

```bash
git reset 6bb532d       # Reset `greet` to point before the first merge.
git rebase main greet   # Rebase greet onto main.
```

Resolve conflicts and continue the rebase.

```bash
git add lib/hello.sh
git rebase --continue   # Continue the rebase and add a comment for the commit.
```

## Merging Greet into Main

```bash
git switch main
git merge greet
```

## Understanding Fast-Forwarding and Differences

| | |
| :---: | :--- |
| __merge__ | Combines changes from two branches by creating a new commit that records the history of both. |
| __rebase__ | Moves the entire feature branch to begin on the tip of the target branch, rewriting history to create a linear sequence of commits. |
| __fast-forward__ | A special case of merge that happens when the target branch is directly behind the feature branch, allowing the branch pointer to simply “move forward” without any extra commits. |
