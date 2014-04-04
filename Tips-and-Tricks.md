**Important note: The ideas listed here are not officially supported.** Please do not open issues about them. If you are not willing to take that risk please stick to the usage described in the [documentation](https://github.com/gmarik/Vundle.vim/blob/master/doc/vundle.txt).
## Installing plugins in different and non standard places
The function `vundle#config#rc` can take one optional string argument to change the default prefix where all the plugins are installed (the default is `~/.vim/bundle`). This way to change the location of your plugins is documented in the [help file](https://github.com/gmarik/Vundle.vim/blob/master/doc/vundle.txt#L78-L80) and the README. This method will affect the location of *all* plugins. There is also the `name` option which is manly designed to resolve name conflicts between plugins (see the relevant [help section](https://github.com/gmarik/Vundle.vim/blob/master/doc/vundle.txt#L155-L167)).

If you only want to have one or some plugins in a special location there are two other ways available. If your system supports it you can use symlinks. Just put any `Plugin 'something'` line in your vimrc and run `VundleUpdate`. The plugin will be installed to `~/.vim/bundle` (if you did not change the default location). Now just move this new plugin folder somewhere else and symlink it back into `~/.vim/bundle`. In a UNIX shell you can do it like this:
```shell
cd ~/.vim/bundle
mv something the/place/you/like
ln -s the/place/you/like/something .
```

If your system does not support symlinks (or if you do not want the extra symlink to be around) you can still force Vundle to put the plugin in any place you like. To do this you use the `name` option and provide it with a relative path from `~/.vim/bundle` to the directory where you want the plugin to be. This means you can write this in your vimrc:
```vim
Plugin 'something', {'name': 'somwhere/subfolder/plug1'}
Plugin 'something-else', {'name': '../../somewhere/outside/plug2'}
```
Now Vundle will clone the plugin 'something' into `~/.vim/bundle/somewhere/subfolder/plug1` and the plugin 'something-else' into `~/somewhere/outside/plug2`. These two directories will be added to your `&runtimepath` in Vim so the plugins will be loaded automatically.