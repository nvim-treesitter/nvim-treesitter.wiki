## [vim-plug](https://github.com/junegunn/vim-plug)

Put this in your `init.vim`

```vim
Plug 'nvim-treesitter/nvim-treesitter', {'do': ':TSUpdate'}  " We recommend updating the parsers on update
```

## [packer.nvim](https://github.com/wbthomason/packer.nvim)

Add this to the `packer` `startup` function.

```lua
    use {
        'nvim-treesitter/nvim-treesitter',
        run = ':TSUpdate'
    }
```

## [dein.vim](https://github.com/Shougo/dein.vim)

Add this to your `init.vim`

```vim
call dein#add('nvim-treesitter/nvim-treesitter', {'hook_post_update': 'TSUpdate'})
```