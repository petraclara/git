# Check it out

## Restore First Snapshot

```bash
$ git restore --source HEAD~2 .
$ cat hello.sh
#!/bin/bash

echo "Hello, $1"
```

Since the first "snapshot" was 2 commits ago we can restore the working tree to that state
using the [revision format](https://git-scm.com/docs/gitrevisions#Documentation/gitrevisions.txt-revnegHEADmaster3)
`HEAD~2`.

### Restore Second Recent Snapshot

```bash
$ git restore --source HEAD~ .
$ cat hello.sh
#!/bin/bash

# Default is "World"
echo "Hello, $1"
```

### Return to Latest Version

```bash
$ git restore --staged --worktree .
$ cat hello.sh
#!/bin/bash

# Default is "World"
name=${1:-"World"}
echo "Hello, $name"
```

Without specifying a restore source the command defaults to using `HEAD` as the source,
therefore removing the need to specify a commit hash.
