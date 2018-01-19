Common Vundle issues and their solutions

#### E492: Not an editor command: ^M

Check your git EOL setting, it might be changing them;

`git config --global core.autocrlf input`

or:

`:set fileformat=unix
:w
`

_references: [#445](https://github.com/gmarik/vundle/issues/445), [#492](https://github.com/gmarik/vundle/issues/492), [#554](https://github.com/gmarik/vundle/issues/554)_

#### E117: Unknown function: vundle#begin

Verify the directory you installed Vundle actually exists (e.g. `bundle/vundle.vim`)

Check `:scriptnames` to see which directory Vundle is loading from (or if loading at all)

Check that you have pulled the latest version of Vundle

_references: [#506](https://github.com/VundleVim/Vundle.vim/issues/506), [#553](https://github.com/VundleVim/Vundle.vim/issues/553), [#640](https://github.com/VundleVim/Vundle.vim/issues/640)_