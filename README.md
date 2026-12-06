# Homebrew tap for GenACGT

GenACGT reads a whole-genome kit on your Mac (Apple silicon, macOS 26 or later): haplogroups, the files YFull and
GEDmatch take, and, if you ask for it, a report of known disease variants. Nothing is sent anywhere.
Source, releases, and documentation: https://github.com/Okungurov/GenACGT

```sh
brew install okungurov/genacgt/genacgt
ln -sf "$(brew --prefix)/opt/genacgt/GenACGT.app" ~/Applications/GenACGT.app
```

`brew upgrade genacgt` updates it. The formula is the way in: what it installs opens at once. The cask
(`brew install --cask okungurov/genacgt/genacgt`) is quarantined by macOS, so the app needs Open Anyway once,
since GenACGT is signed ad hoc, not with an Apple Developer ID.

Before `brew uninstall genacgt`, use GenACGT › Uninstall GenACGT… to remove the data it keeps.
