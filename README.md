# Kernel-Hunter's Homebrew tap

```bash
brew install --cask kernel-hunter/boost/boost
```

## Boost

A free, open source Mac app for memory and disk space.
[Website](https://kernel-hunter.github.io/boost/), [source](https://github.com/Kernel-Hunter/boost).

Boost is signed with a local certificate rather than notarized, because
notarization needs a paid Apple Developer account. This cask clears the
quarantine flag for you, so the app opens normally. If macOS still refuses to
open it, clear the flag yourself:

```bash
xattr -dr com.apple.quarantine /Applications/Boost.app
```

You can also build it from source, which avoids the question entirely.

After the first install, Boost updates itself.
