# Pretty Git Log

```
git config --global alias.lg "log --pretty=format:'%C(green)%h%Creset, %C(cyan)%an%Creset, %C(yellow)%cd%Creset, %s %C(red bold)%d%Creset' --date=format:'%Y-%m-%d %H:%M:%S' --since=4.weeks"
```

To export to a text file with a fuzzy search:

```
git log --pretty=format:'%h, %an, %cd, %s %d' --date=format:'%Y-%m-%d %H:%M:%S' -- **/EstimationSettings.cs > log.txt
```

More information can be found on [Github documentation](https://git-scm.com/docs/pretty-formats).
