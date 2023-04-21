## Too many times googling commands

### recursive sed replace
```shell
$ git grep -rl oldtext . | xargs sed -i 's/oldtext/newtext/g'
```

### dash-case to camelCase example
```sh
git grep -rl "r-color('\([^\)]*\)-\([^\)]*\)')" . | xargs sed -i "s/r-color(\([^\)]*\)-\([^\)]*\))/r-color(\1\u\2)/g"
```

## Bash memo

### Array

```shell
ARRAY_VAR_NAME=()
ARRAY_VAR_NAME+=("first item" "second item")
ARRAY_VAR_NAME+=("third item" "fourth item")

JOIN_STRINGS=$(printf)

SEPARATOR=','
JOIN_STRING=$(printf "$SEPARATOR%s" "${ARRAY_VAR_NAME[@]}")
```

## directory rights

```sh

# project root
find . -type d | grep -v .git/ | grep -v bin/ | xargs chmod 775 # rwxrwxr-x
find . -type f | grep -v .git/ | grep -v bin/ | xargs chmod 664 # rw-rw-r--
# bin
find bin -type f | xargs chmod 775
# .git/
find .git -type d | xargs chmod 755
find .git/objects -type f | xargs chmod 444
find .git -type f | grep -v .git/objects/ | xargs chmod 644
```