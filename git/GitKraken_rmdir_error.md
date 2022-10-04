# GitKraken rmdir error

Files are locked when GitKraken tries to switch as another IDE has hold of them. 

This might work:

```
git config submodule.recurse true --local
```
