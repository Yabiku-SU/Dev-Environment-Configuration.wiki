⚠️ Homebrew is required.
Follow the [Homebrew setup guide](https://github.com/Yabiku-SU/Dev-Environment-Configuration/wiki/Homebrew) before continuing.

## 1. Install iTerm2

Run:
```sh
brew install --cask iterm2
```

After installation, close your terminal and launch iTerm2.

## 2. Install Git

If Git is not installed, run:
```sh
brew install git
```

## 3. Install Oh My Zsh

Run:
```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

## 4. Install PowerLevel10K Theme for Oh My Zsh

Run:
```sh
git clone https://github.com/romkatv/powerlevel10k.git $ZSH_CUSTOM/themes/powerlevel10k
```

Verify installation:
```sh
ls ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes
```

Then edit your Zsh config:
```sh
nano ~/.zshrc
```
Set the theme line to:
```sh
ZSH_THEME="powerlevel10k/powerlevel10k"
```

💡 Nano shortcuts:
`Ctrl + O` — save changes
`Ctrl + X` — exit editor

Restart iTerm2 after saving.

## 5. Configure PowerLevel10K

When iTerm2 starts, it will prompt you to install Meslo Nerd Font — press y to confirm.
After the font installs, the Powerlevel10k configuration wizard should start automatically.

If it doesn’t, run:
```sh
p10k configure
```

## 6. Install ZSH Plugins

Run for install zsh-autosuggestions:
```sh
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
```
Run for install zsh-syntax-highlighting:
```sh
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```
Edit the ”~/.zshrc” file:
```sh
nano ~/.zshrc
```
And modify the plugins line:
```sh
plugins=(git zsh-autosuggestions zsh-syntax-highlighting)
```

Load these new plugins by relaunch iTerm2 or running:
```sh
source ~/.zshrc
```

## 7. Change iTerm2 theme

In iTerm2 settings go to `Profiles` - `Colors` and import new color preset from [repo](https://github.com/Yabiku-SU/Dev-Environment-Configuration/blob/main/iTerm2%20Themes/Monokai_Pro_(Filter_Spectrum).itermcolors)

***

## Sources & References

[Homebrew](https://brew.sh)

[iTerm2](https://iterm2.com)

[Oh My Zsh](https://ohmyz.sh/#install)

[PowerLevel10K Theme](https://github.com/romkatv/powerlevel10k)