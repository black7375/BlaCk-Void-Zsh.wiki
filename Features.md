<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [More Info BVZSH Functions](#more-info-bvzsh-functions)
    - [BVZSH System](#bvzsh-system)
    - [Utility - `[Can run without args]`](#utility---can-run-without-args)
- [Easy Input](#easy-input)
    - [Auto Pair](#auto-pair)
    - [Fix](#fix)
    - [Display info](#display-info)
        - [Alias Tip](#alias-tip)
        - [Tab Completion](#tab-completion)
        - [History Substring Search](#history-substring-search)
    - [Integration with Fzf.](#integration-with-fzf)
    - [Git](#git)
    - [Git X Fzf](#git-x-fzf)
    - [Moving Directory](#moving-directory)
- [Terminal Utility](#terminal-utility)
    - [h](#h)
    - [Internet Tools](#internet-tools)
    - [URL Tools](#url-tools)
    - [Terminal Image Viewer](#terminal-image-viewer)
    - [Weather](#weather)
    - [Map](#map)

<!-- markdown-toc end -->

# More Info BVZSH Functions
## BVZSH System
* `zsh-clean`: Remove bytecode cleaner
* `zsh-help`: help message
* `zsh-update`: update config files, plugin, clean files
* `zsh-compile`: BVZSH compile
* `font-update`: update nerdfont
* `history-clear`: zsh history clear
* `histoty-restore`: history restore
* `zsh-uninstall`: BVZSH uninstaller

## Utility - `[Can run without args]`
* `ex FILE_NAME`: extract files(`FILE_NAME`)
* `img FILE_NAME`: show image(`FILE_NAME`) with terminal
* `ip-info [IP_NUM]`: show IP(`IP_NUM`) information
* `numfiles [DIRECTORY]`: show number of files
* `repeat NUM COMMAND`: run the `command` repeatedly(`NUM`)
* `urlshort URL`: make `URL` short
* `weather [LOCALE LANGUAGE(option)]`: show weather
* [fzf utils](https://github.com/junegunn/fzf/wiki/Examples)
  * `vg` with line number -> `vgl`
  * `tm` -> `ftm`
  * `install`(homebrew cask) -> `bcip`
  * `unstall`(homebrew cask) -> `bccp`


# Easy Input
## Auto Pair
![autopair](https://user-images.githubusercontent.com/25581533/66255632-e4ceb580-e7c0-11e9-9586-3a7c542fbc2d.png)
Match parentheses, quotes, etc.

## Fix
![autofix](https://user-images.githubusercontent.com/25581533/66258723-8b2bb280-e7e3-11e9-970d-3ff45df7fec0.png)
If you can’t find the command, suggest a correction.  
If the execution is not done properly, just typing `fuck`. It will suggest.

## Display info
### Alias Tip
![aliastip](https://user-images.githubusercontent.com/25581533/66258746-e2ca1e00-e7e3-11e9-9526-341f31266247.png)
Commands that can be abbreviated are indicated by a `Alias tip`.

### Tab Completion
![completion1](https://user-images.githubusercontent.com/25581533/66258849-f3c75f00-e7e4-11e9-8dea-7c34f452bc3d.png)
![completion2](https://user-images.githubusercontent.com/25581533/66258867-26715780-e7e5-11e9-980e-1ca1afab9a91.png)
If you press **’\<TAB\>’** while typing command, it is recommended to divide by category.

### History Substring Search
|![hss1](https://user-images.githubusercontent.com/25581533/66258899-8a941b80-e7e5-11e9-963c-5de08600b3be.png)|![hss2](https://user-images.githubusercontent.com/25581533/66258928-01311900-e7e6-11e9-8780-611482ae58e4.png)|
|---|---|

You can search history by pressing the **up(↑) arrow** key.

## Integration with Fzf.
![fzf](https://user-images.githubusercontent.com/25581533/53681129-334a3c00-3d28-11e9-97b1-b0cd56aac3af.png)

* **Ctrl+t**: File, Directory select.(Multiple selecting use <TAB>)
* **Ctrl+r**: History select.
* **Alt+c**: Directory select.
* `Command **` +**\<TAB\>**: Select after `vi **` as input.
* `ssh`, `telnet`, `kill`, `unset`, `export`..etc with integration.

Please refer to [fzf](https://github.com/junegunn/fzf#key-bindings-for-command-line) for more information.


**Other examples**
![fzf1](https://user-images.githubusercontent.com/25581533/66257960-7860b000-e7da-11e9-88d8-382c86f4866c.png)
![fzf2](https://user-images.githubusercontent.com/25581533/66257956-726acf00-e7da-11e9-8aa1-bd2a7311cfbc.png)
![fzf3](https://user-images.githubusercontent.com/25581533/66257962-7ac30a00-e7da-11e9-84dd-47c1a2d28784.png)
![fzf4](https://user-images.githubusercontent.com/25581533/66257965-7f87be00-e7da-11e9-8e21-e616c209929d.png)

## Git
Very simple to use git.
* `c`: commit
* `a`: add
* `p`: push
* `u`: pull
* `r`: remote
* `s`: status

## Git X Fzf
![forgit](https://user-images.githubusercontent.com/25581533/57051067-a0436900-6cba-11e9-93bb-df84b795d0b2.png)
`glo` screenshot.
* `ga`: git add
* `glo`: git log
* `gi`: gitignore
* `gd`: git diff
* `gcf`: git checkout
* `gss`: git stash
* `gclean`: git clean

## Moving Directory
![mvd](https://user-images.githubusercontent.com/25581533/53681139-4ceb8380-3d28-11e9-8e92-9549302afdc0.png)

* `bookmark [mark]`:Bookmark to [mark].
* `jump [mark]`:Move to [mark].
* `showmarks [mark]`:Show [mark]’s directory.
* `deletemark [mark]`:Delete [mark].
* `cd <dots>`: Move to the upper directory by the number of <dots>.
* `j [keyword]`: Move to [keyword] similar directory.

# Terminal Utility
## h
![h](https://user-images.githubusercontent.com/25581533/66260356-ae149180-e7f8-11e9-845a-67dc49852c7e.png)
Highlight multiple letters.

## Internet Tools
![internettools](https://user-images.githubusercontent.com/25581533/53681148-6ee50600-3d28-11e9-909c-674b0b359ebb.png)
* `prettyping`: Show pretty ping.
* `ip-info`: Show ip info.

## URL Tools
![urltools](https://user-images.githubusercontent.com/25581533/66258586-f96f7580-e7e1-11e9-9500-191e080ea75d.png)
* `urlencode`: URL-encodes the given string
* `urldecode`: URL-decodes the given string
* `urlshort`: URL-shorten the given string

## Terminal Image Viewer
![img viewer test](https://user-images.githubusercontent.com/25581533/53681154-80c6a900-3d28-11e9-8510-385e49f173f2.png)
Show image like preview.  
You can use with command `img`

**Useage**: `img FILE_NAME TIME`
**(TIME default 2s)**

`img` Feature
* **Supported**: Konsole, Xterm, Urxvt, Terminology, Yakuake, Terminal.app
* **Unsupported**: Terminator, Hyper, Tilix, gnome terminal, Guake, LXterminal, Putty, Alacritty

for unsupported Terminals  
use [tiv](https://github.com/radare/tiv) or [fim](https://www.nongnu.org/fbi-improved/)

for iTerm2  
use [imgcat](https://www.iterm2.com/documentation-images.html)

**Other examples**
![img viewer fox](https://user-images.githubusercontent.com/25581533/66239368-a55a8780-e734-11e9-8500-c101c190e573.png)
![img viewer oil](https://user-images.githubusercontent.com/25581533/66238421-8c50d700-e732-11e9-96d9-ab389ca0e637.png)


## Weather
![weather](https://user-images.githubusercontent.com/25581533/53681166-a6ec4900-3d28-11e9-80d3-a010cba7fa83.png)
It's [wttr.in](https://wttr.in/)'s wrapper.

**Useage**:  
`weather` or `weather LOCALE LANGUAGE(option)`

**Default Language**: Your system’s language


## Map
![map](https://user-images.githubusercontent.com/25581533/53681169-abb0fd00-3d28-11e9-9cf1-85bf29227ab2.png)
**Useage**: 
`map`
