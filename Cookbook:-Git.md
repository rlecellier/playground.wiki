## mv renamed files on a previous commit
```sh
$ git log
>> previous commit 
>> commit rename a.txt to b.txt + change on b.txt
```

```sh
$ git rebase -i "previous commit"
==== interactive rebase interface ====
edit previous commit
pick commit rename
==== interactive rebase interface ====
```

```sh
$ git log
>> edit previous commit
```

```sh
$ git mv a.txt b.txt
$ git commit -m 'mv commit'
$ git log
>> edit previous commit
>> mv commit
```

```sh
$ git rebase --continue
```

:warning: conflict on b.txt > ! accept all incoming changes !
```sh
$ git add b.txt && git rebase --continue
$ git log  
>> edit previous commit
>> mv commit
>> commit rename a.txt to b.txt + change on b.txt
```