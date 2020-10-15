A C compiler is required to compile the parsers needed for nvim-treesitter.

*Hint: this page was written by a Linux user. So this article needs some extensions and verification by Windows users. Feel free to contact us on [Zulip](https://nvim-treesitter.zulipchat.com)!*

- Please extend this article
- Report issues when using the plugin with Windows
- Create a issue if you wish to be able download pre-compiled parsers with `:TSInstall`
- Help to support MSVC toolchain

## Which C compiler will be used?

nvim-treesitter will check whether the following executables are in `%PATH%` 
```lua
M.compilers = { vim.fn.getenv('CC'), "cc", "gcc", "clang" }
```

You can change the order in which the compiler is chosen. The following will use `clang` for compiliation and `gcc` if `clang` is not executable.
```lua
require 'nvim-treesitter.install'.compilers = { "clang", "gcc" }
```

## Mingw toolchain

Since this is using the well tested compilers that we use on Linux/MacOS it should work fairly easy and without any surprises.

- Install [git](https://git-scm.com/downloads) (not required on newer versions of Windows 10, `tar` is installed and `curl` is bundled with Neovim) 
- Install [MinGW toolchain](http://www.mingw.org/)
    - Via [chocolatey](https://chocolatey.org/install): `choco install mingw` (in admin powershell)
- Start Neovim in a refreshed environment: `refreshenv`
- Install parsers in Neovim via `:TSInstall c`, `:TSInstall cpp` 

## LLVM (Clang)

- Install [git](https://git-scm.com/downloads) (not required on newer versions of Windows 10, `tar` is installed and `curl` is bundled with Neovim)
- Install LLVM
     - Via [chocolatey](https://chocolatey.org/install): choco install llvm (in admin powershell)
- Validate LLVM bin folder on PATH
- Start Neovim in a refreshed environment: `refreshenv`
- Install parsers in Neovim via `:TSInstall c`, `:TSInstall cpp`


## MSVC

**Warning: cl.exe isn't supported at the moment! We need Windows users that can confirm that the issued compile commands are correct!**

You can get the MSVC toolchain here: https://visualstudio.microsoft.com/de/downloads/ (Visual Studio Build Tools)

Try out https://github.com/nvim-treesitter/nvim-treesitter/pull/347 (check the changes introduced by this PR first).
Ensure that Neovim is launched in a environment where `cl.exe` is available (e.g. Visual Studio developer console).
Then, you should be able to compile parsers with `:TSInstall c`. Please try out pure C parsers `:TSInstall c` and parsers with C++ scanners `:TSInstall cpp`.


## Pre-compiled parsers

We're working to provide pre-compiled parser libraries soon. You can download parsers from our CI from this [PR](https://github.com/nvim-treesitter/nvim-treesitter/pull/417):

https://github.com/nvim-treesitter/nvim-treesitter/suites/1185574404/artifacts/17388329

The `*.so` files have to a directory `parser` in your runtime path (e.g. the `parser` directory of `nvim-treesitter`).

## Troubleshooting

- Some users reported that `refreshenv` was not enough for gcc to compile the files correctly. They needed a reboot.

- If you get this errors:

1. `uv_dlopen` cant find module

2. `*.so` is not valid WIN32 application

Follow this steps:

1. Install LLVM(for clang support) Instrucions are above.

2. Make `clang` the compiler to be used by nvim-treesitter. Put the following line somewhere in you lua config.
```lua
require 'nvim-treesitter.install'.compilers = { "clang" }
```

3. Reinstall the parsers using `:TSUpdate`

4. Install parsers in Neovim via `:TSInstall c`, `:TSInstall cpp` 
