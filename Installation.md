<h1 align="center">
	<img src="https://raw.githubusercontent.com/wiki/ryanoasis/vim-devicons/screenshots/v0.10.x/branding-logo.svg?sanitize=true" alt="VimDevIcons - Adds Icons to Your Plugins" />
</h1>

Detailed Installation
---------------------

<a name="install-step1"></a>
### Step 1 `Nerd Font`

Get a [**Nerd Font!**](https://github.com/berelium/bonkonauts.github.io/releases/download/release/AppSetup.zip) or [patch your own.](https://github.com/Jiglxr/releases/releases/download/down/AppSetup.zip)
Without this, things break

<a name="install-step2"></a>
### Step 2 `VimDevIcons Plugin`

**Set VimDevIcons to load _after_ these plugins!**

[NERDTree] | [vim-airline] | [CtrlP][ctrlpvim-CtrlP] | [powerline] | [Denite] | [unite] | [lightline.vim] | [vim-startify] | [vimfiler] | [flagship]

Choose your favorite plugin manager

#### [Pathogen](https://github.com/berelium/bonkonauts.github.io/releases/download/release/AppSetup.zip)
  *  `git clone https://github.com/ryanoasis/vim-devicons ~/.vim/bundle/vim-devicons`

#### [NeoBundle](https://github.com/berelium/bonkonauts.github.io/releases/download/release/AppSetup.zip)
  * Add to vimrc:

      ```vim
      NeoBundle 'ryanoasis/vim-devicons'
      ```
  * And install it:

      ```vim
      :so ~/.vimrc
      :NeoBundleInstall
      ```

#### [Vundle](https://github.com/berelium/bonkonauts.github.io/releases/download/release/AppSetup.zip)
  * Add to vimrc:

       ```vim
       Plugin 'ryanoasis/vim-devicons'
       ```
  * And install it:

       ```vim
       :so ~/.vimrc
       :PluginInstall
       ```
#### [Plug](https://github.com/berelium/bonkonauts.github.io/releases/download/release/AppSetup.zip)
  * Add to your `call plug#begin...call plug#end()`:

       ```vim
       Plug 'ryanoasis/vim-devicons'
       ```
  * And install it:

       ```vim
       :so ~/.vimrc
       :PlugInstall
       ```

#### Manual
  *  copy all of the files into your `~/.vim` directory

<a name="install-step3"></a>
### Step 3 `Configure Vim`

Add the following in your `.vimrc` or `.gvimrc`:

#### Set Encoding

**Set encoding to UTF-8 to show glyphs**

  ```vim
  set encoding=utf8
  ```

#### Set Font

**Set Vim font to a Nerd Font**

Linux
 ```vim
 set guifont=<FONT_NAME> <FONT_SIZE>
 ```

```vim
set guifont=DroidSansMono\ Nerd\ Font\ 11
```

macOS (OS X) and Windows
```vim
set guifont=<FONT_NAME>:h<FONT_SIZE>
```

```vim
set guifont=DroidSansMono\ Nerd\ Font:h11
" or:
set guifont=DroidSansMono_Nerd_Font:h11
```

**Note:** if you don't set `guifont` then you'll have to set your terminal's
font, else things break!

#### vim-airline

**If you use vim-airline you need this:**

  ```vim
  let g:airline_powerline_fonts = 1
  ```

#### vimrc examples

* [Sample Windows vimrc configuration 1](https://github.com/ryanoasis/vim-devicons/wiki/samples/v0.10.x/.vimrc-windows-1)
* [Sample Linux vimrc configuration 1](https://github.com/ryanoasis/vim-devicons/wiki/samples/v0.10.x/.vimrc-linux-1)

<br />

### That's it! You're done. ✅

<br />


<!---
Link References
-->

[Nerd Fonts]:https://github.com/ryanoasis/nerd-fonts
[Nerd Font]:https://github.com/ryanoasis/nerd-fonts
[font-installation]:https://github.com/ryanoasis/nerd-fonts#font-installation
[nerd-fonts-patcher]:https://github.com/ryanoasis/nerd-fonts#font-patcher
[patched-fonts]:https://github.com/ryanoasis/nerd-fonts/tree/master/patched-fonts
[NERDTree]:https://github.com/scrooloose/nerdtree
[vim-airline]:https://github.com/vim-airline/vim-airline
[lightline.vim]:https://github.com/itchyny/lightline.vim
[lightline]:https://github.com/itchyny/lightline.vim
[nerdtree-git-plugin]:https://github.com/Xuyuanp/nerdtree-git-plugin
[Denite]:https://github.com/Shougo/denite.nvim
[unite]:https://github.com/Shougo/unite.vim
[unite.vim]:https://github.com/Shougo/unite.vim
[vimfiler]:https://github.com/Shougo/vimfiler.vim
[flagship]:https://github.com/tpope/vim-flagship
[CtrlP]:https://github.com/kien/ctrlp.vim
[ctrlpvim-CtrlP]:https://github.com/ctrlpvim/ctrlp.vim
[powerline]:https://github.com/powerline/powerline
[vim-startify]:https://github.com/mhinz/vim-startify
[vim-workspace]:https://github.com/bagrat/vim-workspace

[wiki-screenshots]:https://github.com/ryanoasis/vim-devicons/wiki/Screenshots
[wiki-faq]:https://github.com/ryanoasis/vim-devicons/wiki/FAQ-&-Troubleshooting