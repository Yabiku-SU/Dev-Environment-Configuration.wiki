⚠️ Homebrew is required. Check [guide](https://github.com/Yabiku-SU/Dev-Environment-Configuration/wiki/Homebrew)

## 1. Install iTerm2

Run command:
```sh
brew install --cask iterm2
```

After install close terminal and run iTerm2

## 2. Install Git

If you don’t have it installed, install git as well:
```sh
brew install git
```

## 3. Install Oh My Zsh

Run this to install Oh My Zsh:
```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

## 4. Install PowerLevel10K Theme for Oh My Zsh

Run this to install PowerLevel10K:
```sh
git clone https://github.com/romkatv/powerlevel10k.git $ZSH_CUSTOM/themes/powerlevel10k
```

Check if PowerLevel10K install completely:
```sh
ls ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes
```

Now we need to edit `~/.zshrc` file:
```sh
nano ~/.zshrc
```
and set new theme `ZSH_THEME="powerlevel10k/powerlevel10k"`

💡 Nano hotkeys: `control+O` - save changes. `control+X` - exit.

Now we can Restart iTerm2.

## 5. Configure PowerLevel10K

After run iTerm2 it ask to install Meslo Nerd Font. Install the font by pressing “y”.

After install font you should be seeing the PowerLevel10K configuration process. If you don’t, run the following:

```sh
p10k configure
```