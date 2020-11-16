# Sources
`deoplete.nvim` will display completions for existing plugins that provide
completions via `omnifunc`.  The plugins listed below are specifically made for
`deoplete.nvim`.

If you are a source author, please update this list with a link to your repo
and short description of your plugin.

See also [vim helpfile](https://github.com/Shougo/deoplete.nvim/search?l=Text&q=%22EXTERNAL+SOURCES%22&type=&utf8=%E2%9C%93)
for complete list of sources

# Languages

| Languages  | Name/Link                                                                  | Description                                                                                                      |
| ---        | ---                                                                        | ---                                                                                                              |
| Many       | [neco-syntax](https://github.com/Shougo/neco-syntax)                       | Provides completions using keywords from the language's syntax highlight file (e.g. 'article' will be completed in html https://github.com/vim/vim/blob/master/runtime/syntax/html.vim)                                                           |
| Many       | [deoplete-tabnine](https://github.com/tbodt/deoplete-tabnine)              | Integration with [TabNine](https://tabnine.com/) - a machine learning-based all-language autocompleter |
|            | [LanguageClient-neovim](https://github.com/autozimu/LanguageClient-neovim) | Integration with various language servers.                                                                       |
|            | [deoplete-vim-lsp](https://github.com/lighttiger2505/deoplete-vim-lsp) |deoplete source for [vim-lsp](https://github.com/prabirshrestha/vim-lsp)                                                                       |
| Clang      | [deoplete-clangx](https://github.com/Shougo/deoplete-clangx)                  | Asynchronous C/C++/Objective-C/Objective-C++ completion for Neovim.                                              |
| Clojure    | [async-clj-omni](https://github.com/SevereOverfl0w/async-clj-omni)         | Provides async clojure completion through [nrepl-python-client](https://github.com/cemerick/nrepl-python-client) |
| D          | [deoplete-d](https://github.com/landaire/deoplete-d)                       | Adds auto-complete support for the `D` programming language to Vim                                                       |
| Elixir     | [alchemist.vim](https://github.com/slashmili/alchemist.vim)                |                                                                                                                  |
| Elm        | [deoplete-elm](https://github.com/pbogut/deoplete-elm)                     |                                                                                                                  |
| F#         | [deoplete-fsharp](https://github.com/callmekohei/deoplete-fsharp)          | Provides Intellisense completions for FSharp (engin: [deopletefs](https://github.com/callmekohei/deopletefs) ) , fast speed                                                                    |
| F#         | [deoplete-fsharp2](https://github.com/callmekohei/deoplete-fsharp2)          | Provides Intellisense completions for FSharp (engin: [FsAutoComplete](https://github.com/fsharp/FsAutoComplete) ) , middle speed                                                                     |
| Go         | [deoplete-go](https://github.com/deoplete-plugins/deoplete-go)                        | Asynchronous Go completion for Neovim.                                                                                   |
| Haskell         | [neco-ghc](https://github.com/eagletmt/neco-ghc)                      | A completion plugin for Haskell, using ghc-mod
| Javascript | [autocomplete-flow](https://github.com/wokalski/autocomplete-flow)         | source for javascript via [flow](https://flowtype.org)                                                              |
| Javascript | [deoplete-ternjs](https://github.com/carlitux/deoplete-ternjs)             | Based on tern_for_vim and deoplete-jedi                                                                             |
| Mathematica | [vim-mma](https://github.com/VoldikSS/vim-mma)                            | Syntax and completion support for [Wolfram Mathematica](https://wolfram.com/language/) |
| OCaml      | [deoplete-ocaml](https://github.com/copy/deoplete-ocaml)                   | Asynchronous OCaml completion using [Merlin](https://github.com/ocaml/merlin).
| PHP        | [deoplete-phpactor](https://github.com/kristijanhusak/deoplete-phpactor)   | Asynchronous PHP completion using [phpactor](https://github.com/phpactor/phpactor).                                   |
| PHP        | [deoplete-padawan](https://github.com/pbogut/deoplete-padawan)             | Asynchronous PHP completion using padawan.php.                                                                        |
| PHP        | [phpcd.vim](https://github.com/php-vim/phpcd.vim)                          | phpcd.vim is a more smart, lightweight, yet powerful plugin for php. The deoplete support has been added.            |
| Python     | [deoplete-jedi](https://github.com/deoplete-plugins/deoplete-jedi)                    | Python completion using Jedi.                                                                                    |
| Ruby       | [Bignyanco](https://github.com/takkii/Bignyanco)          | Ruby method completion use ruby-dictionary3 (in).                                                                   |
| Ruby       | [totolot](https://github.com/takkii/totolot)          | Ruby method completion use ruby-dictionary3 (out).                                                                   |
| Ruby       | [Jet-black-wing](https://github.com/takkii/Jet-black-wings)          | Ruby method completion use ruby.
| Rust       | [vim-racer](https://github.com/racer-rust/vim-racer)                       | Rust completion and navigation via Racer.                                                                 |
| Rust       | [deoplete-rust](https://github.com/sebastianmarkow/deoplete-rust)          | Rust completion for Neovim (Deoplete) via Racer.
| Scala       | [MinTab](https://github.com/takkii/MinTab)          | Scala method completion use dictionary.                                                                   |
| Swift      | [deoplete-swift](https://github.com/landaire/deoplete-swift)               | Adds auto-complete support for the Swift programming language to Vim                                             |
| SQL Server | [deoplete-mssql](https://github.com/jjohnson338/deoplete-mssql)             | Provides auto-complete support for Microsoft SQL Server                                                                  |
| SQL | [vim-dadbod-completion](https://github.com/kristijanhusak/vim-dadbod-completion)             | Provides auto-complete support for PostgreSQL, MySQL and MSSQL via vim-dadbod                                                                  |
| Typescript | [nvim-typescript](https://github.com/mhartington/nvim-typescript)  | This is the deoplete source for typescript via tsserver                                                          |                            |
| VimL       | [neco-vim](https://github.com/Shougo/neco-vim)                             | Provides completions for Vim commands                                                                            |
| Zsh        | [deoplete-zsh](https://github.com/deoplete-plugins/deoplete-zsh)                      | Provides completions for zsh                                                                                     |

# Misc

| Name/Link                                                                  | Description                                    |
| ---                                                                        | ---                                            |
| [deoplete-abook](https://github.com/fszymanski/deoplete-abook) | Completion of email addresses in Mutt using abook contacts stored in a plain text database |
| [deoplete-emoji](https://github.com/fszymanski/deoplete-emoji) | Completion of emoji codes |
| [deoplete-github](https://github.com/SevereOverfl0w/deoplete-github)       | Issue and title completions in commit messages |
| [deoplete-notmuch](https://github.com//paretje/deoplete-notmuch)   |    Mail address completion using notmuch        |
| [deoplete-khard](https://github.com/nicoe/deoplete-khard) | Completion of email addresses from carddav using [khard](https://github.com/scheibler/khard) |
| [deoplete-minisnip](https://github.com/joereynolds/deoplete-minisnip) | Completion for snippets made with vim-minisnip |
| [tmux-complete](https://github.com/wellle/tmux-complete.vim) | Completion of words in adjacent tmux panes |
| [webcomplete](https://github.com/thalesmello/webcomplete.vim) | Completion of words from the currently open web page in your browser |
| [deoplete-biblatex](https://github.com/lionawurscht/deoplete-biblatex) | Completion of ids from biblatex files |
| [deoplete-mu](https://github.com/Nelyah/deoplete-mu) | Completion of email addresses using the [mu](https://github.com/djcb/mu) mail indexer/searcher |
| [deoplete-goobook](https://github.com/kloki/deoplete-goobook) | Completion of email addresses and names from your google contacts using [goobook](https://gitlab.com/goobook/goobook) |
| [deoplete-wp-hooks](https://github.com/Mte90/deoplete-wp-hooks) | Completion of WordPress hooks and auto detection of actions and filters |
| [deoplete-greek](https://github.com/Inazuma110/deoplete-greek) | Completion of Greek letters |
| [vim-floaterm](https://github.com/voldikss/vim-floaterm) | Completion from within specific builtin terminals |