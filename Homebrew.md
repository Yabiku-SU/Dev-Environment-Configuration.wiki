## 1. Check if Homebrew is installed

Run one of the following commands:
```sh
which brew
```
or
```sh
brew --version
```
If you see no output, it means Homebrew is not installed.


## 2. Install Homebrew

Follow the installation instructions on the [official website](https://brew.sh/).

Or open up a terminal window and install Homebrew with the following command:
```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## 3. Add Homebrew To Path

After the installation is complete, check the “Next steps” section in your terminal.
You may need to run a few setup commands, for example:
```sh
echo '# Set PATH, MANPATH, etc., for Homebrew.' >> /Users/scratch/.zprofile
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/scratch/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Notes:
* The exact commands may vary depending on your macOS user and shell.
* Using `~/.zprofile` is typical for zsh, the default shell in macOS.

***

## Sources & References

[Homebrew](https://brew.sh)