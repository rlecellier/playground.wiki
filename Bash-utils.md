# Too many times googling cmds

## recursive sed replace
```
$ grep -rl oldtext . | xargs sed -i 's/oldtext/newtext/g'
```