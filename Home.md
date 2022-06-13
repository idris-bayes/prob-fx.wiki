I found it easiest to
1. Edit `~/.pack/user/pack.toml`
2. Add 
```
[custom.all.wasabaye]
type = "github"
url = "https://github.com/idris-bayes/wasabaye"
commit = "master"
ipkg = "wasabaye.ipkg"
```
3. Run `pack update-db`
-----------
Right now, this is not directly supported, but here is a workaround: You can install pack-admin (via pack install-app pack-admin). Next, add the git repos plus branch to use to file $HOME/.pack/db/HEAD.toml. You can now fetch the latest commits of all packages on the given branches with pack-admin extract-from-head "$HOME/.pack/db/[name-of-collection].toml". If you have added your packages to the list of autoinstall libraries in your pack.toml file, pack will automatically update these packages if necessary.