# Find files and text in the shell

Each command searches the current folder (`.`) and everything inside it.

## Find files by name

```bash
find . -name '*.md'          # names ending in .md
find . -iname 'readme*'      # ignore upper and lower case
find . -type d -name src     # folders only
```

Quote the pattern so that `find`, not the shell, expands the `*`.

## Find files by age or size

```bash
find . -type f -mtime -1     # changed in the last 24 hours
find . -type f -size +1024k  # larger than 1 MiB
```

## Use the files you found

```bash
find . -name '*.md' -exec wc -l {} +     # count the lines in each match
find . -type f -name '*.md' | wc -l      # how many files match
find . -path ./.git -prune -o -type f -print   # list files, skipping .git
```

`{} +` hands the file names to the command, and names with spaces stay whole.

## Find text inside files

```bash
grep -rn 'TODO' .            # show file name and line number
grep -rin 'todo' .           # ignore case
grep -rl 'TODO' .            # list matching file names only
grep -rnw 'log' .            # whole word: "log", not "login"
grep -rnF 'a[0]' .           # plain text, not a pattern
```

## Search only some files

```bash
grep -rn --include='*.py' 'import' .
grep -rn --exclude-dir=.git 'TODO' .
```
