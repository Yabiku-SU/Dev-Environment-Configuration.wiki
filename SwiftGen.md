## Installation

Run:

```sh
brew install swiftgen
```

## New project configuration

1. Copy the [swiftgen.yml](https://github.com/Yabiku-SU/Dev-Environment-Configuration/blob/main/swiftgen.yml) file into your project root folder.

2. In Xcode, go to `Build Phases` → + → New Run Script Phase.
Rename it to `[Swiftgen] Generate constants` and add the following script:

```sh
export PATH="$PATH:/opt/homebrew/bin"

if which swiftgen > /dev/null; then
  swiftgen
else
  echo "warning: SwiftGen not installed, check Readme.md for instructions"
fi
```

3. Enable the checkbox `Show environment variables in build log`

4. In the project root folder, run:

```sh
swiftgen
```

5. Create Aliases for Easier Access

Create a new Swift file in the Resources folder named SwiftGenAliases.swift, and add the following code:

```swift
import Foundation

typealias Assets = Asset.Assets
typealias Colors = Asset.Colors
typealias Strings = L10n
typealias Fonts = FontFamily.OpenSans
```

## Sources & References

[SwiftGen — GitHub Repository](https://github.com/SwiftGen/SwiftGen)