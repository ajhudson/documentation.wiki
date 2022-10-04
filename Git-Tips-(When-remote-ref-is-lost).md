# When remote ref is lost

When I once got an error like this \(reference names are copied from stackoverflow so ignore them\):

```
error: cannot lock ref 'refs/remotes/origin/feature/crm-importer/web-service-invoker': unable to resolve reference 'refs/remotes/origin/feature/crm-importer/web-service-invoker': reference broken
From https://gitlab.com/Utilitgroup/Futura
 ! [new branch]      feature/crm-importer/web-service-invoker -> origin/feature/crm-importer/web-service-invoker
  (unable to update local ref)
```

I did this to view all references:

```
git for-each-ref
```

This showed broken references:

```
warning: ignoring broken ref refs/remotes/origin/feature/crm-importer/web-service-invoker
```

I went to the refs folder under `.git` and **_deleted_** the offending file \(which in this example is called "web\-service\-invoker"\):

![image](https://user-images.githubusercontent.com/15981649/193929299-897bb95c-3c82-4ee5-884c-912745b3f77c.png)

If you open this file up in Notepad\+\+ it will have a load of 'NULLs' when it should have a hash:

If it does NOT look like the below and does have repeated 'NULL's then this why the reference is broken:

![image](https://user-images.githubusercontent.com/15981649/193929338-90d2842c-6468-478f-98da-bbb21bf2be59.png)

Then I did a `git fetch origin` to bring the reference to the branch back:

```
git fetch origin feature/crm-importer/web-service-invoker
```

Which seems to have brought it back:

```
From https://github.com/Utiligroup/Futura

 * branch                feature/crm-importer/web-service-invoker -> FETCH_HEAD

 * [new branch]          feature/crm-importer/web-service-invoker -> origin/feature/crm-importer/web-service-invoker
```

The upstream will need to be reset the next time you want to push:

```
git push --set-upstream origin feature/crm-importer/web-service-invoker
```
