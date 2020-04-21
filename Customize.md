<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Prior knowledge](#prior-knowledge)
    - [File Load](#file-load)
        - [FAQ: Can I get zsh's load order info?](#faq-can-i-get-zshs-load-order-info)
    - [Theme Load](#theme-load)
- [Let's Start Custom !!](#lets-start-custom-)
    - [Support Features](#support-features)
    - [Zsh Plugins](#zsh-plugins)
    - [Theme Mode](#theme-mode)
    - [Color Mode](#color-mode)
    - [Icon Mode](#icon-mode)

<!-- markdown-toc end -->
# Prior knowledge
## File Load
![load_order](https://user-images.githubusercontent.com/25581533/66082147-73b2b680-e5a4-11e9-81e8-54b54864b5a2.PNG)
* `BlaCk-Void.zshenv`: Add to path some things(`Application`, `bin`, `.local.bin` ..etc) that might be in your **home** directory(`~/`) and the location of **package manager**'s(`cargo`, `linux brew`, `snap`, ..etc) bin.
* `BlaCk-Void.zshrc`: Main Setting File.
* `autoload/*`: Various functions, set to lazyload([autoload](http://zsh.sourceforge.net/Doc/Release/Shell-Builtin-Commands.html)) immediately after calling BlaCk-Void.zshrc.  
See [Features](https://github.com/black7375/BlaCk-Void-Zsh/wiki/Features) for more information on the functions.
* `~/.ztheme` or `BlaCk-Void.ztheme`: Customable theme setting file, load before normal plugins load.
* `lib/*`: Loaded at the end of `BlaCk-Void.zshrc`.
* `complition/*`: Add from `lib/completion` to `$fpath`.
* `BlaCk-Void.zlogin`: Optimization related settings, such as byte compilation in the background.

### FAQ: Can I get zsh's load order info?
See [here](https://blog.flowblok.id.au/2013-02/shell-startup-scripts.html).

## Theme Load
![ztheme-structure](https://user-images.githubusercontent.com/25581533/66234729-63781400-e729-11e9-84db-9539d32a36f3.PNG)
Theme consists of `Color Mode`, `Icon Mode`, and `Theme Mode`.

***Color Definition*** and ***Icon Definition*** execute immediately, and ***Apply to Theme*** executes when `Theme Definition`.

# Let's Start Custom !!
**Plugin**
* **Create file** to your home.
* Restrictions: Work only in `~/.zplugins`
```
touch ~/.zplugins
```

**Theme**
* **Copy file** to your home.
* Restrictions: Work only in `~/.ztheme`
```
cp $BVZSH/BlaCk-Void.ztheme ~/.ztheme
```
* Apply Setting  
Restart terminal or Start new session
* FAQ: Can not change during use?  
This isn’t supported by [powerlevel10k](https://github.com/romkatv/powerlevel10k#i-am-getting-an-error-zsh-bad-math-expression-operand-expected-at-end-of-string).

## Support Features
* Install zsh plugins
* Theme Mode, Color Mode, Icon Mode

## Zsh Plugins
Write along the [Zplugin WIKI](https://zdharma.org/zplugin/wiki/INTRODUCTION/).
* **Things that will help.**
* [awesome-zsh-plugins](https://github.com/unixorn/awesome-zsh-plugins)
* [BVZSH Setting](https://github.com/black7375/BlaCk-Void-Zsh/blob/8ed62665394ce74b0be3ac363f571fc4355a3ff3/BlaCk-Void.zshrc#L180)
* [zplugin-configs](https://github.com/zdharma/zplugin-configs)

## Theme Mode
* `THEME MODE` list: `auto`, `powerline`, `simple`, `powerline-single`, `simple-single`
* **auto**  
Default is `powerline`.  
When not support xterm or 256 color, `simple` theme Activate.
* **Powerline**
![powerline-nerd](https://user-images.githubusercontent.com/25581533/53680999-40fec200-3d26-11e9-8ca5-5c3723e6acdf.png)
* **Simple**
![simple-nerd](https://user-images.githubusercontent.com/25581533/55165124-306c2b00-51b0-11e9-9871-9ee998ed5bbd.png)
* **Powerline - Single**
![powerline-nerd-single](https://user-images.githubusercontent.com/25581533/66234908-d71a2100-e729-11e9-83d8-79fd08150728.png)
* **Simple - Single**
![simple-nerd-single](https://user-images.githubusercontent.com/25581533/66234895-cff31300-e729-11e9-8d13-07212c736b89.png)
* **Things that will help.**
* Compatible with [Powerlevel9k](https://github.com/Powerlevel9k/powerlevel9k)  
Powerlevel9k's documents: [README](https://github.com/Powerlevel9k/powerlevel9k/blob/master/README.md), [show off your config](https://github.com/Powerlevel9k/powerlevel9k/wiki/Show-Off-Your-Config), [Stylizing Your Prompt](https://github.com/Powerlevel9k/powerlevel9k/wiki/Stylizing-Your-Prompt), [User Segments](https://github.com/Powerlevel9k/powerlevel9k/wiki/User-Segments).  
[Powerlevel10k](https://github.com/romkatv/powerlevel10k)'s configs: [configs](https://github.com/romkatv/powerlevel10k/tree/master/config), [purepower](https://github.com/romkatv/dotfiles-public/blob/2d27deefd928175b80d681fc06eb2791848591fd/.purepower).
* BlaCk-Void-Zsh's [Ztheme Doc](https://github.com/black7375/BlaCk-Void-Zsh/blob/master/BlaCk-Void.ztheme).
* Design
  * [Oh-My-Zsh](https://github.com/robbyrussell/oh-my-zsh)'s [themes](https://github.com/robbyrussell/oh-my-zsh/wiki/Themes), [external themes](https://github.com/robbyrussell/oh-my-zsh/wiki/External-themes).
  * [ZIM](https://github.com/zimfw/zimfw)'s [theme](https://github.com/zimfw/zimfw/wiki/Themes).
  * [Bash-it](https://github.com/Bash-it/bash-it)'s [theme](https://github.com/Bash-it/bash-it/wiki/Themes).

## Color Mode
* `COLOR MODE` list: `auto`, `flex`, `fixed`
* **auto**  
Default is `fixed`.  
When not support xterm or 256 color, `flex` color Activate.
* **flex**  
Use the default color of the terminal scheme.
* **fixed**  
Use X-Term's color to show a constant color (in most cases)
* **Compare**

| SCHEME /COLOR MODE  |  Flex |  Fixed  |
|---|---|---|
|  Breeze | ![bvzsh-flex-breeze](https://user-images.githubusercontent.com/25581533/65835651-e3fed500-e323-11e9-91f7-7cd89608daa7.png)  |  ![bvzsh-fixed-breeze](https://user-images.githubusercontent.com/25581533/65835646-d5b0b900-e323-11e9-887f-4efab4537048.png) |
|  Oxygen  |  ![bvzsh-flex-oxygen](https://user-images.githubusercontent.com/25581533/65835754-03e2c880-e325-11e9-80b8-d44d46ffc5af.png) |  ![bvzsh-fixed-oxgen](https://user-images.githubusercontent.com/25581533/65835749-edd50800-e324-11e9-8a06-d47ad0f58982.png) |
| Linux | ![bvzsh-flex-linux](https://user-images.githubusercontent.com/25581533/65835787-6045e800-e325-11e9-8506-33b6d45bdc68.png) | ![bvzsh-fixed-linux](https://user-images.githubusercontent.com/25581533/65835783-4f957200-e325-11e9-82d7-eb6abdae63e3.png) |
| Black&Green |  ![bvzsh-flex-b g](https://user-images.githubusercontent.com/25581533/65835815-b74bbd00-e325-11e9-85a7-971122a1e8c1.png) | ![bvzsh-fixed-b g](https://user-images.githubusercontent.com/25581533/65835819-c3d01580-e325-11e9-9fc5-95e0fbf73611.png) |
* **Things that will help.**
* Arch Wiki: [Zsh-Colors](https://wiki.archlinux.org/index.php/Zsh#Colors)
another [Xterm Colors](https://jonasjacek.github.io/colors/).
* **Useful `command` list**
![color code](https://user-images.githubusercontent.com/25581533/79830100-3f61e480-8394-11ea-9ae0-cc9db202831b.png)
* `for code ({000..255}) print -P -- "$code: %F{$code}This is how your text would look like%f"`: Show xterm **256 colors**.
* `getColorCode foreground`: How colors are applied to the foreground.  
`getColorCode background`: How colors are applied to the background.
* `POWERLEVEL9K_{ELEMENT}_FOREGROUND=COLOR`: Apply color to theme's **forground**.    
`POWERLEVEL9K_{ELEMENT}_BACKGROUND=COLOR`: Apply color to theme's **background**.

## Icon Mode
* `ICON MODE` list: `auto`, `nerd`, `powerline`
* **auto**  
auto: Default is `nerd`.  
When ssh or root, `powerline` icon Activate.
* **nerd font**
![nerd-font](https://user-images.githubusercontent.com/25581533/66235434-03826d00-e72b-11e9-867d-0613bfdd3c1d.png)
You can download patched fonts from [yanoasis/nerd-fonts](https://github.com/ryanoasis/nerd-fonts).  
Installer recommend font is [Hack Nerd Font](https://github.com/ryanoasis/nerd-fonts/tree/master/patched-fonts/Hack).
* **powerline font**
![powerline-font](https://user-images.githubusercontent.com/25581533/66236185-c28b5800-e72c-11e9-9dca-bbda6bc44efe.png)
You can download patched fonts from [powerline/fonts](https://github.com/powerline/fonts)
* **Things that will help.**
* [Nerd Font](https://www.nerdfonts.com/), [Powerline Extra Symbols](https://github.com/ryanoasis/powerline-extra-symbols), [Unicode Table](https://unicode-table.com/)
* **Useful `command` list**
* `get_icon_names`: Show applied icons.
* `POWERLEVEL9K_{ICONNAME}_ICON=ICON`: Apply icon to theme.
