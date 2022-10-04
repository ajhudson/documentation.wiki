# Packfile issues

Might see something like this:

```
error: packfile .git/objects/pack/pack-fc833e907547dae96ab21b351fd9fea572d82ab3.pack claims to have 573 objects while index indicates 653 objects
```

`git fsck` will find and report issues

`git remote prune origin --dry-run` can show which branch is problematic:

```
error: packfile .git/objects/pack/pack-fc833e907547dae96ab21b351fd9fea572d82ab3.pack claims to have 573 objects while index indicates 653 objects

error: packfile .git/objects/pack/pack-fc833e907547dae96ab21b351fd9fea572d82ab3.pack claims to have 573 objects while index indicates 653 objects

error: refs/remotes/origin/feature/xptop/FUTURAPD-6372 does not point to a valid object!

error: packfile .git/objects/pack/pack-fc833e907547dae96ab21b351fd9fea572d82ab3.pack claims to have 573 objects while index indicates 653 objects
```

Go to `C:\Git\Futura\.git\refs\remotes\origin\feature\xptop` and delete the `FUTURAPD-6372` file.

Another `remote prune origin --dry-run` will still report some pack issues.

Try deleting the below from \`C:\\Git\\Futura\\.git\\objects\\pack\`:
![image](https://user-images.githubusercontent.com/15981649/193928274-7d8b6e1b-abbe-4a1c-96b0-64bd2e7c69b3.png)

Running `git remote prune origin --dry-run` reports no errors

Run `git remote prune origin` and `git gc` for good measure.

Also had to run `git update-ref -d refs/remotes/origin/feature/xptop/FUTURAPD-6372` 
