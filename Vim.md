## vim
- `<leader>` = <kbd>Space</kbd>
- **splits**
  - current window:   `:b <N/bufname>`
  - v-split:   `:vsp | b <N/bufname>`
  - h-split: `:sp | b <N/bufname>`
  - v-resize: `<leader>9` / `<leader>0`
  - h-resize: `<leader>-` / `<leader>=`
- `/<to-replace>` -> `ggn` -> `cgn` -> `<replacement>` -> `.` (to repeat next)


| Behaviour                                | Keys
| ---------------------------------------- | ------------------------------------------------------------------------------ |
| select all                               | `ggVG`                                                                         |
| go to beginning of the line              | `^`                                                                            |
| go to end of the line                    | `$`                                                                            |
| go to line <n>                           | `:_num_`                                                                       |
| delete line(s)                           | `dd`                                                                           |
| delete from cursor to line end           | `S-d`                                                                          |
| delete till x                            | `dtx`                                                                          |
| duplicate line(s)                        | `yyp`                                                                          |
| fast selection                           | `<visual>`                                                                     |
| go to matching bracket                   | `%`                                                                            |
| move line(s) up                          | `ddkP` or `:m<-N>`                                                             |
| move line(s) down                        | `ddp` or `:m<+N>`                                                              |
| go to definition                         | `C-]` (ctags)                                                                  |
| go back (from definition)                | `C-t` (ctags)                                                                  |
| peek definition                          |                                                                                |
| change all occurrences                   | `<leader>s` / `:%s`                                                            |
| split editor up/down/left/right          | (see **splits** above)                                                         |
| set `PASTE` mode                         | <kbd>F1</kbd>                                                                  |
| reveal (in) explorer                     | <kbd>F2</kbd> (NERDTree)                                                       |
| run make                                 | <kbd>F3</kbd>                                                                  |
| run shell cmd prompt                     | <kbd>F4</kbd>                                                                  |
| toggle show whitespace                   | <kbd>F5</kbd>                                                                  |
| toggle spell check                       | `<leader>ss`                                                                   |
| preview git changes                      | `<leader>gs`                                                                   |
| close git changes                        | `<leader>gk`                                                                   |
| jump to next/prev method                 | `]m` / `[m`                                                                    |
| fold selection                           | `zf`                                                                           |
| open fold                                | `zo`                                                                           |
| delete fold                              | `zd`                                                                           |
| prepend on multiple lines                | `C-v -> S-i -> <text> -> ESC`                                                  |
| append on multiple lines                 | `C-v -> $ -> S-A -> <text> -> ESC`                                             |
| (replace) copy current word under cursor | `C-r-w`                                                                        |
| macro                                    | `qa -> <actions> -> <normal>q`; `@a` to apply                                  |
| _Python:_ run selection in interpreter   | `<visual><leader>py`                                                           |
| _Haskell:_ run selection in interpreter  | `<visual><leader>hs`                                                           |
| _LaTeX:_ suggest citations               | `<C-x><C-o>`                                                                   |







