# Git commits to commit

## Create subdirectory hello, and add content to file hello.sh within it

```bash
mkdir hello
cd hello
code hello.sh   # Create and copy the required content into hello.sh using vscode.
```

## Initialise git repository within hello

```bash
git init
```

## Check status

```bash
$ git status

On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        hello.sh

nothing added to commit but untracked files present (use "git add" to track)
$ git add hello.sh
```

Checking the status prompted that I add untracked files, so I added them.

## Change the content in hello.sh

Updated the content in `hello.sh`

## Stage the changed file and commit the changes

```bash
$ git add hello.sh
$ git commit -m "Add hello.sh file"
$ git status
On branch main
nothing to commit, working tree clean
```

Checking the status of the repository confirms that the working tree is clean.

## Modify the hello.sh file to include comments and stage it

Updated the contents of hello.sh.

To make 2 separate commits, we need to edit the [hunks](https://www.gnu.org/software/diffutils/manual/html_node/Hunks.html)
that will be added. This can be done with 2 similar commands:

```bash
git add --patch
```

This opens up the `patch` subcommand in interactive mode where you can select the `edit`
subcommand by pressing `e` and then enter. This will then open up an
[editor](https://medium.com/pragmatic-programmers/git-config-core-editor-445c1c9bae9)
where you can edit what will be added. The other alternative:

```bash
git add --edit
```

This is a short cut to the previous command where it skips interactive mode and immediately
opens the editor.

In the editor, there are 3 types of lines categorised by the first character in the line.
Lines that begin with:

- ` ` (__space__) - are lines that are unchanged compared to the files in the index.
- `+` (__plus__)  - are lines that have been added.
- `-` (__dash__)  - are lines that have been removed.

To remove new lines the whole line is deleted.
To keep deleted lines, the `-` is replaced with a ` ` (__space__).
To keep unchanged lines leave them as is.
Save the changes and close the editor to complete the patch.

```bash
git commit -m "Added comment about default value"   # Commit the comment line
git add hello.sh                # Add the rest of the lines
git commit -m "Add variable assignment and echo changes"
```
