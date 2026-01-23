# TAG me

Lesson learned from the [git tag documentation](https://git-scm.com/docs/git-tag#_description),
there are mainly 2 types of tags "annotated" and "lightweight".

> Annotated tags are meant for release while lightweight tags are meant for private or temporary object labels.

## Tag the current version of the repository

```bash
git tag -a -m "version 1" v1    # Tag HEAD with an annotated tag.
```

## Tag the version immediately prior to the current version

```bash
git tag v1-beta HEAD~1  # Lightweight tag.
```

## Navigating Tagged Versions

```bash
git checkout v1
git checkout v1-beta
```

## Listing Tags

`git tag`

or

`git tag --list`
