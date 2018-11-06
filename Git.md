```
git config --global alias.hist "log --pretty=format:'%h %ad | %s%d [%an]' --graph --date=short"
```

```
[alias]
        hist = log --pretty=format:\"%h %ad | %s%d [%an]\" --graph --date=short
        ls = log --oneline
```

Show commits that make add or remove a certain string:
```
git log -S 'LoginViewController'
```
Search commits that contain a log message:
```
git log — all — grep=’day of week’