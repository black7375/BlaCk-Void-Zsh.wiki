# Installation Error
## Icon Broken
![icon-broken](https://user-images.githubusercontent.com/25581533/66502342-fd600800-eaff-11e9-8557-6c4fbb941d5f.png)
### Solution
* Terminal font set to [Nerd Fonts](https://github.com/ryanoasis/nerd-fonts).
* Terminal font set to [Powerline Fonts](https://github.com/powerline/fonts), Set `BVZSH_ICON` to `powerline`.

#### WSL(Windows Subsystem for Linux)
https://medium.com/@slmeng/how-to-install-powerline-fonts-in-windows-b2eedecace58

#### Install fonts in local account(Don't have `sudo` permission)
Move fonts to `~/.local/share/fonts` && `fc-cache -f -v`

## Unknown locale
**Sample**
```
Traceback (most recent call last):
File "/Users/someone/.pyenv/versions/3.7.4/bin/powerline-config", line 20, in <module>    pl = config.create_powerline_logger(args)
File "/Users/someone/.pyenv/versions/3.7.4/lib/python3.7/site-packages/powerline/bindings/config.py", line 226, in create_powerline_logger    common_config = finish_common_config(get_preferred_output_encoding(), config['common'])
File "/Users/someone/.pyenv/versions/3.7.4/lib/python3.7/site-packages/powerline/lib/encoding.py", line 49, in get_preferred_output_encoding    or locale.getdefaultlocale()[1]
File "/Users/someone/.pyenv/versions/3.7.4/lib/python3.7/locale.py", line 568, in getdefaultlocale    return _parse_localename(localename)
File "/Users/someone/.pyenv/versions/3.7.4/lib/python3.7/locale.py", line 495, in _parse_localename    raise ValueError('unknown locale: %s' % localename)ValueError: unknown locale: UTF-8
```

### Solution
Set your [locale](https://docs.moodle.org/dev/Table_of_locales) to `~/.zshenv`.

**Sample - en_US**
```
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8
```
**Sample - ko_KR**
```
export LC_ALL=ko_KR.UTF-8
export LANG=ko_KR.UTF-8
```

## WSL Performance
[Issue #17](https://github.com/black7375/BlaCk-Void-Zsh/issues/17)

### Solution
Reference: [microsoft/WSL#4256 (comment)](https://github.com/microsoft/WSL/issues/4256#issuecomment-509051495)

Create a /etc/wsl.conf with
```
[automount]
enabled = false

[interop]
appendWindowsPath = false
```

You'll need to do a wsl.exe --shutdown after the change (or reboot).

# Update Error
## `zinit` Repository not found.
Developer of the zplugin removing the repo and creating a new one with zinit.
```
remote: Repository not found.
fatal: repository 'https://github.com/zdharma/zplugin.git/' not found
remote: Repository not found.
fatal: repository 'https://github.com/zdharma/zplugin.git/' not found
Compiling Zinit (zcompile)...
Reloading Zinit for the current session...
```

### solution
```
cd $ZPLUGIN_DIR
git remote set-url origin https://github.com/zdharma/zinit.git  
```
