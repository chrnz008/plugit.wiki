use plugin/plugit.vim to auto download the latest version of plugit

- vim9script
```vimscript
vim9script

# not gonna carry plug with me vro
var data_dir = has('win64') ? "~/vimfiles" : "~/.config/vim" #linux doesnt support batch
if empty(glob(data_dir .. '/plugit.bat'))
        silent execute '!curl -fLo ' .. fnamemodify(data_dir .. '/plugit.bat', ':p:S') .. ' https://github.com/chrnz008/plugit/raw/refs/heads/main/plugit.bat'
endif
```
- vimscript
```vimscript
" not gonna carry plug with me vro
let data_dir = has('win64') ? "~/vimfiles" : "~/.config/vim" "linux doesnt support batch
if empty(glob(data_dir . '/plugit.bat'))
        silent execute '!curl -fLo ' . fnamemodify(data_dir . '/plugit.bat', ':p:S') . ' https://github.com/chrnz008/plugit/raw/refs/heads/main/plugit.bat'
endif
```
- i personally use

``` vim9script
# plugit
var plugit_dir = has('win32') ? '~/vimfiles' : '~/.config/vim'
var plugit_path = plugit_dir .. '/plugit' .. (has('win32') ? '.bat' : '.sh')
#hardcode path stead of $MYVIMDIR for .vimrc style configs
if !filereadable(expand(plugit_path))
	# TODO plugit.sh
	var plugurl = 'https://github.com/chrnz008/plugit/raw/refs/heads/main/plugit.bat'
	silent execute '!curl -fLo ' .. fnamemodify(plugit_path, ':p:S') .. ' ' plugurl
endif
command -nargs=* Plug execute '!' expand(plugit_path) <q-args>
```
