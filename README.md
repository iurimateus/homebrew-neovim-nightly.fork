# neovim-nightly homebrew tap

This homebrew tap automates the installation and updating of the nightly version of Neovim.
I cargo-culted it by removing a `conflict` instruction which caused problems as
mentioned in [issue](https://github.com/benjiwolff/homebrew-neovim-nightly/issues/2).
Use it at your own risks.

## Usage

1. Unlink or uninstall existing neovim `brew unlink neovim`/`brew uninstall neovim`
2. Tap this repository `brew tap cognominal/neovim-nightly.fork`
3. Install neovim nightly `brew install --cask cognominal/neovim-nightly.fork/neovim-nightly`
4. Run neovim using `nvim` in the command line
