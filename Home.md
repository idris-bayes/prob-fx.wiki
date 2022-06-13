Manually
1. Edit `~/.pack/user/pack.toml`
2. Add 
```
[custom.all.wasabaye]
type = "github"
url = "https://github.com/idris-bayes/wasabaye"
commit = "<specific-commit>"
ipkg = "wasabaye.ipkg"
```
3. Run `pack update-db`
-----------

1. You can install pack-admin (via `pack install-app pack-admin`). 
2. Next, add the git repos plus branch to use to file `$HOME/.pack/db/HEAD.toml`. 
E.g. 
```
[db.distributions]
type        = "github"
url         = "https://github.com/idris-bayes/distributions"
commit      = "master"
ipkg        = "distributions.ipkg"
packagePath = false
```

3. You can now fetch the latest commits of all packages on the given branches with `pack-admin extract-from-head "$HOME/.pack/db/HEAD.toml"`. (If you have added your packages to the list of autoinstall libraries in your `pack.toml` file, pack will automatically update these packages if necessary. -- I (Min) didn't find this necessary, so maybe this point is orthogonal)