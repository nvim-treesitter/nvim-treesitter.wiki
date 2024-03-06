A C compiler is required to compile the parsers needed for nvim-treesitter.

*Hint: this page was written by a Linux user. So this article needs some extensions and verification by Windows users. Feel free to contact us on [Matrix](https://app.element.io/#/room/#nvim-treesitter:matrix.org)!*

- Please extend this article
- Report issues when using the plugin with Windows
- Create a issue if you wish to be able download pre-compiled parsers with `:TSInstall`

## How will the parser be downloaded?

As a default, nvim-treesitter will try to use `git` to download the parser packages.
However, checking out git repositories is slow and we can't use `--depth=1` because it will only work on named trees and not the locked
individual commits we're using.

It is recommended to use `curl`+`tar` (which is the default on Linux and MacOS). `curl` is bundled with Neovim and `tar` (BSD tar) is bundled with recent version of Windows. To enable the `curl` option you should:

- [enable creating symbolic links for non-admin users](https://blogs.windows.com/windowsdeveloper/2016/12/02/symlinks-windows-10/) (enable "Developer Mode": https://www.ghacks.net/2016/12/04/windows-10-creators-update-symlinks-without-elevation) or refrain from using parsers that use symbolic links in their repos (tree-sitter-typescript, tree-sitter-ocaml). Otherwise `tar` will fail on extracting those archives on Windows
- switch the default install method to `curl`
  ```lua
   require 'nvim-treesitter.install'.prefer_git = false
  ```


## Which C compiler will be used?

nvim-treesitter will check whether the following executables are in `%PATH%` 
```lua
M.compilers = { vim.fn.getenv('CC'), "cc", "gcc", "clang", "cl", "zig" }
```

You can change the order in which the compiler is chosen. The following will use `clang` for compiliation and `gcc` if `clang` is not executable.
```lua
require 'nvim-treesitter.install'.compilers = { "clang", "gcc" }
```

## Mingw toolchain

Since this is using the well tested compilers that we use on Linux/MacOS it should work fairly easy and without any surprises.

- Install [git](https://git-scm.com/downloads) (not required on newer versions of Windows 10, `tar` is installed and `curl` is bundled with Neovim) 
- Install [MinGW toolchain](https://www.mingw-w64.org/)
    - Via [chocolatey](https://chocolatey.org/install): `choco install mingw` (in admin powershell)
- Start Neovim in a refreshed environment: `refreshenv`
- Install parsers in Neovim via `:TSInstall c`, `:TSInstall cpp` 

## LLVM (Clang)

### Through a package manager

- Install [git](https://git-scm.com/downloads) (not required on newer versions of Windows 10, `tar` is installed and `curl` is bundled with Neovim)
- Install LLVM
     - Via winget(recommended): winget install llvm (in admin powershell)
     - Via [chocolatey](https://chocolatey.org/install): `choco install llvm` (in admin powershell)
- Validate LLVM bin folder on PATH
- Start Neovim in a refreshed environment: `refreshenv`
- Install parsers in Neovim via `:TSInstall c`, `:TSInstall cpp`

### Through Visual Studio

Follow the instructions at [the Microsoft LLVM Support docs](https://learn.microsoft.com/en-us/cpp/build/clang-support-msbuild?view=msvc-170#install-1) to install Clang through the Visual Studio Installer

This installs `x86` and `x64` versions of `clang`. Ensure the version in your `Path` is for the same architecture as Neovim, i.e. if you installed `x64` Neovim, ensure the `x64` version of `clang` (the path will be `C:\BuildTools\VC\Tools\Llvm\x64\bin` or something similar) is in your `Path`.

## MSVC

You can get the MSVC toolchain here: [Visual Studio Build Tools](https://visualstudio.microsoft.com/en/downloads/#build-tools-for-visual-studio-2022)

Ensure that Neovim is launched in a environment where `cl.exe` is available (e.g. Visual Studio developer console), and `cl.exe` architecture matches the one of Neovim. So, if you've downloaded or compiled Neovim for x64, an x64 version of `cl.exe` should be present on PATH. The easiest way to ensure this is to run Neovim via Visual Studio's "x64 Native Tools Command Prompt" console.
Then, you should be able to compile parsers e.g. with `:TSInstall c`.

If you want to use the cl compiler from within a different terminal such as Powershell Core, you can do the following:
1. Open the appropiate Visual Studio command prompt for your arquitecture. i.e.: `x64 Native Tools Command Prompt`
2. Use the `echo` command to export the variables into a temporary file:
```batch
echo PATH=%PATH% >> temp-env.txt
echo INCLUDE=%INCLUDE% >> temp-env.txt
echo LIB=%LIB% >> temp-env.txt
```
3. Then go to your Windows environment variables settings and set the variables accordingly

## Zig

Since it's a cross platform compiler it should work fairly easy and without any surprises.

- Install [git](https://git-scm.com/downloads) (not required on newer versions of Windows 10, `tar` is installed and `curl` is bundled with Neovim) 
- Install [Zig](https://ziglang.org/)
    - Via [scoop](https://scoop.sh/): `scoop install zig`
- Start Neovim
- Install parsers in Neovim via `:TSInstall c`, `:TSInstall cpp` 

## GCC

- Install [git](https://git-scm.com/downloads) (not required on newer versions of Windows 10, `tar` is installed and `curl` is bundled with Neovim) 
- Install gcc
    - Via [scoop](https://scoop.sh/): `scoop install gcc`
    - 64 bit mingw/gcc installer: https://techdecodetutorials.com/download/
- refresh environment variables : `refreshenv`
- Install parsers in Neovim via `:TSInstall c`, `:TSInstall cpp` 

## Pre-compiled parsers (disabled at the moment -> we want to create a proper binary releases in future)

**Important: this feature is disabled at the moment. We want to create proper binary releases for people to download in future**

You can download parsers from our CI via [Actions](https://github.com/nvim-treesitter/nvim-treesitter/actions/workflows/test.yml).
There you need to select from which workflow run you want to download artifacts(pre-compiled parsers). After choosing workflow run scroll down to artifacts and download preferred one.

**Warning: `parsers-windows-latest-gcc-x86_64` are built via frozen Mingw 8.1.0 version on CI. This compiler seems to add dependencies on `libstdc++-6.dll` and `libgcc_s_seh-1.dll` for parsers with C++ scanners. These dependencies may cause inability to load particular parser.**

The `*.so` files have to be placed into a directory `parser` in your runtime path (e.g. the `parser` directory of `nvim-treesitter`).

## Troubleshooting

- Some users reported that `refreshenv` was not enough for gcc to compile the files correctly. They needed a reboot.

- A successfully compiled parser has a `.so` suffix -- it can be loaded just fine. In case you are a beginner and confused with these nixy files and that the parser doesn't activate out-of-box, just follow `:help nvim-treesitter` and enable the relevant modules.

- If you get this errors:

1. `uv_dlopen` cant find module

2. `*.so` is not valid WIN32 application

Follow this steps:

1. Install LLVM(for clang support). Instructions are above.

2. Make `clang` the compiler to be used by nvim-treesitter. Put the following line somewhere in your lua config.
```lua
require 'nvim-treesitter.install'.compilers = { "clang" }
```

3. Reinstall the parsers using `:TSUpdate`

4. Install parsers in Neovim via `:TSInstall c`, `:TSInstall cpp` 
