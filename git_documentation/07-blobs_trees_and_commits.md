# blobs, trees and commits

## Exploring .git/ Directory

| | |
| :---: | :--- |
| `objects/` | contains git objects, ie. the data about the files, commits etc in the repo. |
| `config` | contains project specific configuration options. |
| `refs` | stores pointers to commit objects. |
| `HEAD` | points to the currently checked out branch. |

## Latest Object Hash

```bash
$ git log -1 --format=format:"%H" --all                     # Get hash of the latest object.
a4ef300534edd27dbae38400ebb42c63a9a8748b
$ git cat-file -t a4ef300534edd27dbae38400ebb42c63a9a8748b  # Print type of the object.
commit
$ git cat-file -p a4ef300534edd27dbae38400ebb42c63a9a8748b  # Print content of the object.
tree ed995ea23d7bd43e1aa08f57f2f194a6a44c5489
parent 6b20b8fb246efa27b45f7c1fb6f211573c1bc50b
author Andrew <carsoniskihara@gmail.com> 1768905403 +0300
committer Andrew <carsoniskihara@gmail.com> 1768905403 +0300

added Makefile
```

## Dumping Directory Tree

Dump contents of the tree referenced by the latest commit.

```bash
$ git cat-file -p ed995ea23d7bd43e1aa08f57f2f194a6a44c5489
100644 blob 407082da4bc68dba41102de9599b0a7c9def931b    Makefile
040000 tree c997ccd625f4abf03699ee3c1ad52c95c30e2c12    lib
```

Then dump contents of the `lib` tree object, which reveals the `hello.sh` blob object.

```bash
$ git cat-file -p c997ccd625f4abf03699ee3c1ad52c95c30e2c12
100644 blob a9dcc011310c498adba69fe035797b5b5cdeb441    hello.sh
$ git cat-file -p a9dcc011310c498adba69fe035797b5b5cdeb441
#!/bin/bash

# Default is World
# Author: Jim Weirich weirichjim@bougee.com
name=${1:-"World"}

echo "Hello, $name"
```
