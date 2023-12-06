```
# Install these dotfiles
cd ~
git clone git@github.com:PierrotAWB/dotfiles.git
cd dotfiles
git checkout MacOS
mv ~/dotfiles/* ~/ # Move normal files / directories
shopt -s dotglob
mv ~/dotfiles/* ~/ # Move hidden files / directories
shopt -u dotglob
cd ~
git config --local core.worktree ~

# Brew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install lf nvim bat grep coreutils fzf

# Zsh Syntax Highlighting
mkdir -p ~/.local/share/zsh/plugins
git clone https://github.com/z-shell/F-Sy-H ~/.local/share/zsh/plugins

# Nvim -- extra
python3 -m pip install --user --upgrade pynvim
git clone --depth 1 https://github.com/wbthomason/packer.nvim \
 ~/.local/share/nvim/site/pack/packer/start/packer.nvim
nvim --headless -c 'PackerInstall' -c 'quitall'


# Fzf -- extra
$(brew --prefix)/opt/fzf/install

# Ultisnips
mkdir -p ~/.local/share/nvim/site
git clone git@github.com:PierrotAWB/Snippets.git /tmp/Snippets
mv /tmp/Snippets/* ~/.local/share/nvim/site/Ultisnips/
```


### Misc
- Fonts: [SourceCodePro](https://github.com/ryanoasis/nerd-fonts/tree/master/patched-fonts/SourceCodePro)
- To launch zsh cleanly, `touch ~/.hushlogin`
- Git config options:
```
git config --global rerere.enabled true
git config --global rebase.autosquash true
git config --global push.autoSetupRemote true
```