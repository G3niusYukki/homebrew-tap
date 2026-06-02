# Homebrew Tap for Riptide

A Homebrew tap for installing [Riptide](https://github.com/G3niusYukki/Riptide), a native macOS proxy client built in Swift 6.

## Install

```bash
brew tap G3niusYukki/riptide
brew install riptide
```

## How It Works

The `Formula/riptide.rb` formula is automatically updated by the [Riptide release pipeline](https://github.com/G3niusYukki/Riptide/blob/master/.github/workflows/homebrew.yml) on every GitHub Release. Do not edit the formula by hand.

## Updating

To publish a new version of Riptide:

1. Tag a new release on the main Riptide repo (`git tag vX.Y.Z && git push --tags`)
2. The release workflow will:
   - Build the macOS universal binary
   - Sign and notarize the DMG
   - Create a GitHub Release
   - Trigger the Sparkle update
   - Update this formula with the new version + SHA256

No manual action needed in this repo.
