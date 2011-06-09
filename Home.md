# Vundle Wiki

## FAQ

### Vundle On OSX
- using `filetype off` with stock OSX `vim` (`/usr/bin/vim`) causes vim to exit with non zero error code [in completely valid cases](https://github.com/gmarik/vundle/pull/53). The workaround is to enable filetype before disabling it, like this:
```
filetype on
filetype off
..."your configuration goes here
```

### [[Vundle-for-Windows]]