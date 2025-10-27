## Installation

Run:

```
brew install swiftlint
```

## New project configuration

1. Put [.swiftlint.yml](https://github.com/Yabiku-SU/Dev-Environment-Configuration/blob/main/.swiftlint.yml) to the project folder.

2. Change `ProjectName` in `.swiftlint.yml` file.

3. Add new Run script to the Build Phases with name "[SwiftLint] Lint source code" and following script:

```
export PATH="$PATH:/opt/homebrew/bin"

if which swiftlint > /dev/null; then
  swiftlint
else
  echo "warning: SwiftLint not installed, check Readme.md for instructions"
fi
```

4. Enable checkbox for "Show environment variables in build log"