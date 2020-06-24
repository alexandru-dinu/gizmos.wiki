| Behaviour                         | vscode                     | vim                |
| --------------------------------- | -------------------------- | ------------------ |
| select all                        | `C-a`                      | `ggVG`             |
| go to beginning of the line       | `A-left`                   | `^`                |
| go to end of the line             | `A-right`                  | `$`                |
| go to line <n>                    | `C-g, _num_`               | `:_num_`           |
| delete line(s)                    | `C-S-k`                    | `dd`               |
| delete from cursor to line end    | `C-S-d`                    | `S-d`              |
| delete till x                     |                            | `dtx`              |
| duplicate line(s)                 | `C-d`                      | `yyp`              |
| fast selection                    | `S`                        | `v`                |
| go to matching bracket            | `C-S-/`                    | `%`                |
| move line(s) up                   | `A-up`                     | `ddkP` or `:m<-N>` |
| move line(s) down                 | `A-down`                   | `ddp` or `:m<+N>`  |
| go to definition                  | `S-A-d`                    | `C-]` (ctags)      |
| go back (from definition)         | `S-A-s`                    | `C-t` (ctags)      |
| peek definition                   | `C-A-g`                    |                    |
| change all occurrences            | `S-F2`                     | `<leader>s` / `:%s` |
| insert cursor up                  | `C-S-up`                   | visual mode        |
| insert cursor down                | `C-S-down`                 | visual mode        |
| sidebar visibility                | `S-A-b`                    | N/A                |
| open definition to the side       | `S-A-g`                    |                    |
| split editor up/down/left/right   | `S-A-up/down/left/right`   | (see [splits](https://github.com/alexandru-dinu/gizmos/wiki/Vim-&-VSCode#splits)) |
| reveal (in) explorer              | `S-A-e`                    | `F2` (NERDTree)    |
| run make                          |                            | `F3`               |
| run shell cmd prompt              |                            | `F4`               |
| toggle cursorline                 |                            | `F4`               |
| toggle show whitespace            |                            | `F5`               |
| toggle show cursorline            |                            | `F6`               |
| toggle spell check                |                            | `<leader>ss`       |
| preview git changes               |                            | `<leader>gs`       |
| close git changes                 |                            | `<leader>gc`       |
| jump to next/prev method          |                            | `]m` / `[m`        |
| [Python] run selection in interpreter | | `<visual><leader>py` |
| [Haskell] run selection in interpreter| | `<visual><leader>hs` |
| prepend on multiple lines | | `C-v -> S-i -> <text> -> ESC` |
| append on multiple lines | | `C-v -> $ -> S-A -> <text> -> ESC` |
| (replace) copy current word under cursor | | `C-r-w` |
| macro | | `qa -> <actions> -> <normal>q`; `@a` to apply |
| LaTeX: suggest citations| | `<C-x><C-o>` |

## splits
  - current window:   `:b <N/bufname>`
  - vertical split:   `:vsp | b <N/bufname>`
  - horizontal split: `:sp | b <N/bufname>`   
  - vertical resize: `<leader>9` / `<leader>0`
  - horizontal resize: `<leader>-` / `<leader>=`            
                          
                          
                          
                          
                          
                          
                          