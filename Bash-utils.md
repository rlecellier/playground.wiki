## Too many times googling commands

### recursive sed replace
```
$ git grep -rl oldtext . | xargs sed -i 's/oldtext/newtext/g'
```

## Bash memo

### Array

```
ARRAY_VAR_NAME=()
ARRAY_VAR_NAME+=("first item", "second item")
ARRAY_VAR_NAME+=("third item", "fourth item")

JOIN_STRINGS=$(printf)

SEPARATOR=','
JOIN_STRING=$(printf "$SEPARATOR%s" "${ARRAY_VAR_NAME[@]}")
```