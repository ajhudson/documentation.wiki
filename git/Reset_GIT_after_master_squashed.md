# Reset GIT after master squashed

```
git fetch origin master

git reset --hard FETCH_HEAD

git clean -df
```
