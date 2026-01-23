# Bare repositories

> __What is a bare repository and why is it needed?__
>
> _A bare Git repos­i­to­ry is a repos­i­to­ry that is cre­at­ed with­out a Work­ing Tree._
> _A bare Git repos­i­to­ry is typ­i­cal­ly used as a Remote Repos­i­to­ry that is shar­ing a repos­i­to­ry among sev­er­al dif­fer­ent peo­ple._

Create a bare repository named `hello.git` from the existing `hello` repository.

`git clone --bare hello/ hello.git`

Add the bare hello.git repository as a remote to the original repository hello.

`git remote add shared ../hello.git/`

Update the README.md in the original repository, commit and push the changes to the
shared repository.

```bash
git commit -am "Pushing to bare repo"
git push --all -u shared
```

Switch to the cloned repository `cloned_hello` and pull down the changes just pushed to the shared repository.

```bash
$ git pull ../hello.git/
$ git log --oneline --all
3b5c455 (HEAD -> main) Pushing to bare repo
b11098b (origin/main, origin/HEAD) Changed original REAADME.md
f2bbca7 (origin/greet, greet) Added comment in Makefile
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
