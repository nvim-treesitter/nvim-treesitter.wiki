## Fedora

#### [#961](https://github.com/nvim-treesitter/nvim-treesitter/issues/961) "Error during compilation"

Install `gcc-c++`
```
# sudo dnf install gcc-c++
```

## Ubuntu/Debian

Some lean Ubuntu/Debian distributions (like Docker containers or the "_minimal_" versions) doesn't include build tools like `gcc` & its friends. So, the easiest & by the far the most convenient way to get a C Compiler installed (_and working_) is to install the [`build essentials`](https://packages.debian.org/sid/build-essential) package.

```console
sudo apt-get update && sudo apt-get install build-essential
```