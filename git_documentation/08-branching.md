# Branching

## Create and Switch to New Branch

`git switch -c greet`

Create and add the content to `greeter.sh` inside `lib/`.

```bash
git add lib/greeter.sh
git commit -m "Added greeter.sh"
```

Update `lib/hello.sh` with new content and commit.

```bash
git add lib/hello.sh
git commit -m "Updated hello.sh"
```

Update the `Makefile` with a comment and commit.

```bash
git add Makefile
git commit -m "Added comment in Makefile"
```

Switch back to the `main` branch, compare and show the differences between the `main`
and `greet` branches for `Makefile`, `hello.sh`, and `greeter.sh` files.

```bash
$ git switch main
$ git diff main greet
diff --git a/Makefile b/Makefile
index 407082d..12d4ffb 100644
--- a/Makefile
+++ b/Makefile
@@ -1,3 +1,4 @@
+# Ensure it runs the updated lib/hello.sh file
 TARGET="lib/hello.sh"

 run:
diff --git a/README.md b/README.md
deleted file mode 100644
index d3426d5..0000000
--- a/README.md
+++ /dev/null
@@ -1 +0,0 @@
-This is the Hello World example from the git project.
diff --git a/lib/greeter.sh b/lib/greeter.sh
new file mode 100644
index 0000000..2d14ca5
--- /dev/null
+++ b/lib/greeter.sh
@@ -0,0 +1,6 @@
+#!/bin/bash
+
+Greeter() {
+    who="$1"
+    echo "Hello, $who"
+}
diff --git a/lib/hello.sh b/lib/hello.sh
index a9dcc01..38c758b 100644
--- a/lib/hello.sh
+++ b/lib/hello.sh
@@ -1,7 +1,10 @@
 #!/bin/bash

-# Default is World
-# Author: Jim Weirich weirichjim@bougee.com
-name=${1:-"World"}
+source lib/greeter.sh

-echo "Hello, $name"
+name="$1"
+if [ -z "$name" ]; then
+    name="World"
+fi
+
+Greeter "$name"
```

Create a `README.md` file add content to it and commit.

```bash
git add README.md
git commit -m "Added README.md"
```

Draw a commit tree diagram illustrating the diverging changes between all branches

```bash
$ git log --oneline --all --graph
* 6bb532d (greet) Added comment in Makefile
* 97998e2 Updated hello.sh
* f1d6fbc Added greeter.sh
| * a5e9d09 (HEAD -> main) Added README.md
|/
* a4ef300 added Makefile
* 6b20b8f moved hello into lib/
* d4898c8 Added author details.
* 7aa04fc (tag: v1) feat: hello now changes output based on command line arguments
* 3e274f5 (tag: v1-beta) Added comment
* d455111 first commit
```
