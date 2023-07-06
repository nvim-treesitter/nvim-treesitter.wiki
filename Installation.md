## [vim-plug](https://github.com/junegunn/vim-plug)

Put this in your `init.vim`

```vim
Plug 'nvim-treesitter/nvim-treesitter', {'do': ':TSUpdate'}  " We recommend updating the parsers on update
```

```vim
lua require'nvim-treesitter.configs'.setup{highlight={enable=true}}  " At the bottom of your init.vim, keep all configs on one line
```

## [packer.nvim](https://github.com/wbthomason/packer.nvim)

Add this to the `packer` `startup` function.

```lua
    use {
        'nvim-treesitter/nvim-treesitter',
        run = ':TSUpdate'
    }
```

**Note**: `:TSUpdate` will [cause Packer to fail upon the first installation](https://github.com/nvim-treesitter/nvim-treesitter/issues/3135). It will run correctly when updating. To avoid this, call `nvim-treesitter.install.update()` directly:

```lua
    use {
        'nvim-treesitter/nvim-treesitter',
        run = function()
            local ts_update = require('nvim-treesitter.install').update({ with_sync = true })
            ts_update()
        end,
    }
```

Users of packer.nvim have [reported](https://github.com/nvim-treesitter/nvim-treesitter/issues/1469) that when [using treesitter for folds](https://github.com/nvim-treesitter/nvim-treesitter#folding), they sometimes receive an error "No folds found", or that treesitter highlighting does not apply. A [workaround](https://github.com/nvim-treesitter/nvim-treesitter/issues/1469#issuecomment-1141662730) for this is to set the folding options in an autocmd:
```viml
function FoldConfig()
	set foldmethod=expr
	set foldexpr=nvim_treesitter#foldexpr()
endfunction

autocmd BufAdd,BufEnter,BufNew,BufNewFile,BufWinEnter * :call FoldConfig()
```
Or using lua (nvim >= 0.7.0)
```lua
-- vim.opt.foldmethod     = 'expr'
-- vim.opt.foldexpr       = 'nvim_treesitter#foldexpr()'
---WORKAROUND
vim.api.nvim_create_autocmd({'BufEnter','BufAdd','BufNew','BufNewFile','BufWinEnter'}, {
  group = vim.api.nvim_create_augroup('TS_FOLD_WORKAROUND', {}),
  callback = function()
    vim.opt.foldmethod     = 'expr'
    vim.opt.foldexpr       = 'nvim_treesitter#foldexpr()'
  end
})
---ENDWORKAROUND
```

## [dein.vim](https://github.com/Shougo/dein.vim)

Add this to your `init.vim`

```vim
call dein#add('nvim-treesitter/nvim-treesitter', {'hook_post_update': 'TSUpdate'})
```

## [lazy.nvim](https://github.com/folke/lazy.nvim)

Add this to your `init.lua`:

```lua
require("lazy").setup({{"nvim-treesitter/nvim-treesitter", build = ":TSUpdate"}})
```

If your want to pass options to the plugin, please use the config function:

```lua
  --nvim-treesitter for syntax highlighting
  {
    "nvim-treesitter/nvim-treesitter",
    build = ":TSUpdate",
    config = function () 
      local configs = require("nvim-treesitter.configs")

      configs.setup({
          ensure_installed = { "c", "lua", "vim", "vimdoc", "query", "elixir", "heex", "javascript", "html" },
          sync_install = false,
          highlight = { enable = true },
          indent = { enable = true },  
        })
    end
  },
```


Or add this to a file in your specification directory:

```lua
local M = {
    "nvim-treesitter/nvim-treesitter",
    build = function()
        require("nvim-treesitter.install").update({ with_sync = true })
    end,
}

return { M }
```