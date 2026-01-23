# Local and remote repositories

Change directory into the parent directory `work/` and clone the `hello` repository into
`cloned_hello`.

`git clone hello cloned_hello`

Change directory into `cloned_hello` and display the logs.

```bash
$ git log --oneline --all
f2bbca7 (HEAD -> main, origin/main, origin/greet, origin/HEAD) Added comment in Makefile
10b274d Updated hello.sh
07d0452 Added greeter.sh
0a6d67d hello.sh now prompts for name
a5e9d09 Added README.md
a4ef300 added Makefile
6b20b8f moved hello into lib/
d4898c8 Added author details.
7aa04fc (tag: v1) feat: hello now changes output based on command line arguments
3e274f5 (tag: v1-beta) Added comment
d455111 first commit
```

Display the name of the remote repository and provide more information about it.

```bash
$ git remote -v
origin  /home/akihara/Zone01Kisumu/work/hello/ (fetch)
origin  /home/akihara/Zone01Kisumu/work/hello/ (push)
```

List all the remote and local branches.

```bash
$ git branch --all
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/greet
  remotes/origin/main
```

Change directory back to the original repo and make changes to the `README.md` file and commit.

`git commit -am "Changed original REAADME.md"`

Change directory into `cloned_hello` and fetch the changes from the original repo.

```bash
$ git fetch
$ git log --oneline --all
b11098b (origin/main, origin/HEAD) Changed original REAADME.md
f2bbca7 (HEAD -> main, origin/greet) Added comment in Makefile
10b274d Updated hello.sh
07d0452 Added greeter.sh
0a6d67d hello.sh now prompts for name
a5e9d09 Added README.md
a4ef300 added Makefile
6b20b8f moved hello into lib/
d4898c8 Added author details.
7aa04fc (tag: v1) feat: hello now changes output based on command line arguments
3e274f5 (tag: v1-beta) Added comment
d455111 first commit
```

Merge the changes from the remote `main` branch into the local `main` branch.

`git merge origin/main`

Add a local branch named `greet` tracking the remote `origin/greet` branch.

`git branch --track greet origin/greet`

Add a remote to your Git repository and push the `main` and `greet` branches to the remote.

```bash
git remote add origin https://learn.zone01kisumu.ke/git/akihara/git.git
git push --set-upstream origin main greet
```

> __What is the single git command equivalent to what you did before to bring changes from remote to local main branch?__
>
> _git pull_
