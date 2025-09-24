# MiniTerm.nvim

A minimal terminal plugin for Neovim that leverages native terminal functionality.

## Features

- Floating terminal windows with customizable dimensions
- Multiple predefined terminal configurations (horizontal, vertical, full)
- Support for specialized terminals (lazydocker, gh dash)
- Native Neovim terminal integration
- Minimal performance overhead
- Compatible with Neovim 0.11+

## Installation

With lazy.nvim:

```lua
{
    "miniterm.nvim",
    dev = true, -- Use local development version
    config = function()
        require("miniterm").setup({
            border = 'rounded',
            dimensions = {
                height = 0.8,
                width = 0.8,
            },
            hl = 'Normal',
        })
    end,
}
```

## Usage

### Basic Commands

```lua
require("miniterm").toggle()  -- Toggle default terminal
require("miniterm").open()    -- Open default terminal
require("miniterm").close()   -- Close default terminal
```

### Keymaps Example

```lua
vim.keymap.set('n', '<C-\\>', function() require("miniterm").toggle() end, { desc = 'Toggle terminal' })
vim.keymap.set('n', '<leader>tT', function() require("miniterm").open() end, { desc = 'Open terminal' })
vim.keymap.set('n', '<leader>tC', function() require("miniterm").close() end, { desc = 'Close terminal' })

-- Specialized terminals
vim.keymap.set('n', '<leader>tH', '_horizontal_term_toggle', { desc = 'Horizontal terminal' })
vim.keymap.set('n', '<leader>tV', '_vertical_term_toggle', { desc = 'Vertical terminal' })
vim.keymap.set('n', '<leader>zd', '_lazydocker_toggle', { desc = 'Lazydocker' })
vim.keymap.set('n', '<leader>vG', '_ghdash_toggle', { desc = 'Git Dash' })
```

## Configuration

```lua
require("miniterm").setup({
    border = 'rounded',  -- 'single', 'double', 'rounded', 'solid', 'shadow'
    dimensions = {
        height = 0.8,    -- Percentage of screen height
        width = 0.8,     -- Percentage of screen width
    },
    hl = 'Normal',       -- Highlight group for terminal window
})
```
