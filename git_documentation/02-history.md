# History

## Show the history of the working directory

`git log`

## Show One-Line History

`git log --format=oneline`

## Controlled Entries

### Display the last 2 entries

`git log -n 2`

### Display commits made within the last 5 minutes

`git log --since="5 minutes ago"`

## Personalised Format

`git log --graph --format=format:"%h %cs | %s %d [%an]"`

- __%h__    - abbreviated commit hash
- __%cs__   - committer date, short format (YYYY-MM-DD)
- __%s__    - subject of the commit message
- __%d__    - ref names, like the --decorate option of git-log(1)
- __%an__   - author name
