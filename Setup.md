```zsh
git init
git remote add origin git@github.com:rainyday/dotfiles.git
git branch master origin/master
git fetch
git checkout [--force]
exec zsh
```

```
vim
:!PluginInstall
:q
```