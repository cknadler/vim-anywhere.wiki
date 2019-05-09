

To use [Neovim] with vim-anywhere, replace MacVim with a GUI for
Neovim.

**This no longer works**
## Steps To Replace MacVim with Neovim.app

As of this writing, [Neovim.app] is working as a replacement on macOS
High Sierra 10.13.6 (17G2208) with the steps outlined below.

1. Install vim-anywhere per the [readme][1]
2. Install Neovim.app using Homebrew as described in its [readme][2]
3. Change the path in the ~/.vim-anywhere/.path file to '/usr/local/opt/neovim-dot-app/bin/gnvim'. Here's a one-liner:  
    `echo '/usr/local/opt/neovim-dot-app/bin/gnvim' > ~/.vim-anywhere/.path`
4. Try it out!

This works because MacVim's and Neovim.app's executables accept arguments in the same fashion.

## Potential Alternatives

[VimR] is another very fancy Neovim GUI that may also work as a drop-in replacement.

[Neovim]: https://neovim.io/
[Neovim.app]: https://github.com/rogual/neovim-dot-app
[VimR]: https://github.com/qvacua/vimr#vimr--neovim-refined
[1]: https://github.com/cknadler/vim-anywhere#installation
[2]: https://github.com/rogual/neovim-dot-app#install-via-homebrew
