## Requirements
1. [Git]
2. [Curl]

### Git on Windows

Thanks to [msysgit] installation is trivial:

1. Download [msysgit installer]
2. run downloaded installer and follow instructions
    It's important to configure `PATH` environment variable properly.
    That's why it's recommended to select *Run git from Windows command prompt* option, as shown:
    ![add git to PATH](https://lh6.googleusercontent.com/_SriKiRB4s00/TaJ0MBL7HwI/AAAAAAAAHN0/THGn03fvNkg/msysgit.png)

After installation try running `git --version` within _command prompt_ (press Win-R,  type `cmd`, press Enter) to make sure all good:

    C:\> git --version
    git version 1.7.4.msysgit.0

### Curl on Windows

Installing Curl on Windows is easy as [Curl] is bundled with [msysgit]!
But before it can be used with [Vundle] it's required make `curl` run in _command prompt_.
The easiest way is to create `curl.cmd` with [this content](https://gist.github.com/912993)

    @rem Do not use "echo off" to not affect any child calls.
    @setlocal

    @rem Get the abolute path to the parent directory, which is assumed to be the
    @rem Git installation root.
    @for /F "delims=" %%I in ("%~dp0..") do @set git_install_root=%%~fI
    @set PATH=%git_install_root%\bin;%git_install_root%\mingw\bin;%PATH%

    @if not exist "%HOME%" @set HOME=%HOMEDRIVE%%HOMEPATH%
    @if not exist "%HOME%" @set HOME=%USERPROFILE%

    @curl.exe %*




And copy it to `C:\Program Files\Git\cmd\curl.cmd`, assuming [msysgit] was installed to `c:\Program Files\Git`

to verify all good, run:

    C:\> curl --version
    curl 7.21.1 (i686-pc-mingw32) libcurl/7.21.1 OpenSSL/0.9.8k zlib/1.2.3
    Protocols: dict file ftp ftps http https imap imaps ldap ldaps pop3 pop3s rtsp smtp smtps telnet tftp
    Features: Largefile NTLM SSL SSPI libz

## Vundle on Windows

Run in the _command prompt_:

    > cd %USERPROFILE%
    > git clone http://github.com/gmarik/vundle.git vimfiles/bundle/vundle
    > gvim _vimrc

Then follow the steps 2 and 3 of the [Quick start](https://github.com/gmarik/vundle/blob/master/README.md) with this modification  :

    set rtp+=$HOME/vimfiles/bundle/vundle/

## Trailing Slash issue

Sometimes `Bundle 'rstacruz/sparkup', {'rtp': 'vim/'}` may not work for you. Note the `vim/` part. The trailing slash causes Vim on windows to not load the plugin and may affect others.
Fix is simple, change it to: 

    Bundle 'rstacruz/sparkup', {'rtp': 'vim'} 

see [#193](https://github.com/gmarik/vundle/issues/193) for more details


[Vundle]:http://github.com/gmarik/vundle
[Vundle v0.8]:http://github.com/gmarik/vundle/tag/0.8/
[Git]:http://git-scm.com
[Curl]:http://curl.haxx.se
[msysgit]:http://code.google.com/p/msysgit
[msysgit installer]:http://code.google.com/p/msysgit/downloads/list