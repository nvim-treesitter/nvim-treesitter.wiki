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

The MSVC Toolchain can be obtained either by already having Visual Studio installed or by installing the Visual Studio Build Tools.

Ensure that Neovim is launched in an environment where `cl.exe` - the MSVC C/C++ compiler - is available (e.g. Developer PowerShell/Command Prompt for VS 2022), and that the architecture of `cl.exe` matches the one of Neovim (i.e. if you're using the x64 version of Neovim, you should use the x64 version of cl). From within one of the aforementioned Developer Shells, `cl.exe` should be in `PATH` and you can use `:TSInstall c` from within Neovim.

If you wish to use cl from a different shell than the previously mentioned ones (i.e. PowerShell Core or Windows PowerShell), the easiest method is to modify your session's environment variables. You'll need to copy the values of these variables into a scratch file, then paste their values into session variables you can use.

### Obtaining the Environment Variable Values

From the Developer Shells, you'll need the values for three environment variables: `PATH`, `INCLUDE`, and `LIB`. These have different values from your global environment variables in the Developer Shells.

#### From Developer PowerShell Command Prompt for VS 2022

In this shell, you can obtain the values of the environment variables in a few ways, but the easiest is to use `Write-Host`. This line will print all three at once, each called out and separated by a newline:

```
Write-Host "PATH: $($env:PATH)`n`nINCLUDE: $($env:INCLUDE)`n`nLIB: $($env:LIB)"
```

#### From Developer Command Prompt for VS 2022

The following line will print all three environment variables at once in a similar format to the PowerShell variant:

```
echo PATH: %PATH% && echo. && echo INCLUDE: %INCLUDE% && echo. && echo LIB: %LIB%
```

### Update Using sysdm.cpl

Press the Win + R key to open the Run dialog and enter sysdm.cpl. Press Enter or click OK. In the System Properties dialog, select the Advanced tab, then click the Environment Variables... button in the bottom-right. In the Environment Variables dialog, there are two sections. The top section are variables for the current user and the bottom section are for system-wide environment variables. Modify only the variables for the current user. Append the values you previously obtained for `PATH` to your existing one, and add new ones for `INCLUDE` and `LIB`, pasting those values in respectively. Once finished, click the OK button in the Environment Variables dialog to commit the changes. You'll need to close and re-open any existing shells.

### Update Using PowerShell

If you'd like to do something a bit more spiffy and Linux-like, you can leverage PowerShell User Session Scripts to temporarily modify the Environment Variable PSDrive.

The User Session Script is always named `Microsoft.PowerShell_profile.ps1`, but it's located in different directories depending on which version of PowerShell you're using. If you're using Windows PowerShell (5.x and lower), the file is located in `~\Documents\WindowsPowerShell\`. If you're using PowerShell Core (6.x and greater), the file is located in `~\Documents\PowerShell\`. Regardless, the code to pull this off is the same for each.

Assuming you have the values for the variables from the Developer Shells, you can place the following lines in the User Session Scripts:

```
$Env:PATH += "Values\From\Developer\Shell"
$Env:INCLUDE = "Values\From\Developer\Shell"
$Env:LIB = "Vales\From\Developer\Shell"
```

The next time you run a PowerShell session, these variables will be modified only within the `env:` PSDrive for the lifespan of that session.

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
