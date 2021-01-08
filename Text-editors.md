## vim
- `<leader>` = <kbd>Space</kbd>
- **splits**
  - current window:   `:b <N/bufname>`
  - v-split:   `:vsp | b <N/bufname>`
  - h-split: `:sp | b <N/bufname>`
  - v-resize: `<leader>9` / `<leader>0`
  - h-resize: `<leader>-` / `<leader>=`
- `/<to-replace>` -> `ggn` -> `cgn` -> `<replacement>` -> `.` (to repeat next)


| Behaviour                                | vscode                     | vim                                                                            |
| ---------------------------------        | -------------------------- | ------------------                                                             |
| select all                               | `C-a`                      | `ggVG`                                                                         |
| go to beginning of the line              | `A-left`                   | `^`                                                                            |
| go to end of the line                    | `A-right`                  | `$`                                                                            |
| go to line <n>                           | `C-g, _num_`               | `:_num_`                                                                       |
| delete line(s)                           | `C-S-k`                    | `dd`                                                                           |
| delete from cursor to line end           | `C-S-d`                    | `S-d`                                                                          |
| delete till x                            |                            | `dtx`                                                                          |
| duplicate line(s)                        | `C-d`                      | `yyp`                                                                          |
| fast selection                           | `S`                        | `<visual>`                                                                     |
| go to matching bracket                   | `C-S-/`                    | `%`                                                                            |
| move line(s) up                          | `A-up`                     | `ddkP` or `:m<-N>`                                                             |
| move line(s) down                        | `A-down`                   | `ddp` or `:m<+N>`                                                              |
| go to definition                         | `S-A-d`                    | `C-]` (ctags)                                                                  |
| go back (from definition)                | `S-A-s`                    | `C-t` (ctags)                                                                  |
| peek definition                          | `C-A-g`                    |                                                                                |
| change all occurrences                   | `S-F2`                     | `<leader>s` / `:%s`                                                            |
| insert cursor up                         | `C-S-up`                   | `<visual>`                                                                     |
| insert cursor down                       | `C-S-down`                 | `<visual>`                                                                     |
| sidebar visibility                       | `S-A-b`                    | N/A                                                                            |
| open definition to the side              | `S-A-g`                    |                                                                                |
| split editor up/down/left/right          | `S-A-up/down/left/right`   | (see [splits](https://github.com/alexandru-dinu/gizmos/wiki/Text-editors#vim)) |
| set `PASTE` mode                           | N/A                        | <kbd>F1</kbd>                                                       |
| reveal (in) explorer                     | `S-A-e`                    | <kbd>F2</kbd> (NERDTree)                                                       |
| run make                                 |                            | <kbd>F3</kbd>                                                                  |
| run shell cmd prompt                     |                            | <kbd>F4</kbd>                                                                  |
| toggle show whitespace                   |                            | <kbd>F5</kbd>                                                                  |
| toggle show cursorline                   |                            | <kbd>F6</kbd>                                                                  |
| toggle spell check                       |                            | `<leader>ss`                                                                   |
| preview git changes                      |                            | `<leader>gs`                                                                   |
| close git changes                        |                            | `<leader>gc`                                                                   |
| jump to next/prev method                 |                            | `]m` / `[m`                                                                    |
| fold selection                           |                            | `zf`                                                                           |
| open fold                                |                            | `zo`                                                                           |
| delete fold                              |                            | `zd`                                                                           |
| prepend on multiple lines                |                            | `C-v -> S-i -> <text> -> ESC`                                                  |
| append on multiple lines                 |                            | `C-v -> $ -> S-A -> <text> -> ESC`                                             |
| (replace) copy current word under cursor |                            | `C-r-w`                                                                        |
| macro                                    |                            | `qa -> <actions> -> <normal>q`; `@a` to apply                                  |
| _Python:_ run selection in interpreter   |                            | `<visual><leader>py`                                                           |
| _Haskell:_ run selection in interpreter  |                            | `<visual><leader>hs`                                                           |
| _LaTeX:_ suggest citations               |                            | `<C-x><C-o>`                                                                   |








