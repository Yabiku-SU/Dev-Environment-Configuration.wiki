## Installation

Run:

```
brew install swifatlint
```

## New project configuration

1. Copy the [.swiftlint.yml](https://github.com/Yabiku-SU/Dev-Environment-Configuration/blob/main/.swiftlint.yml) file into your project root folder.

2. Open `.swiftlint.yml` and update the `ProjectName` value to match your project.

3. In Xcode, go to `Build Phases` → + → New Run Script Phase.
Rename it to `[SwiftLint] Lint source code` and add the following script:

```
export PATH="$PATH:/opt/homebrew/bin"

if which swiftlint > /dev/null; then
  swiftlint
else
  echo "warning: SwiftLint not installed, check Readme.md for instructions"
fi
```

4. Enable the checkbox `Show environment variables in build log`

## Sources & References

[SwiftLint — GitHub Repository](https://github.com/realm/SwiftLint)