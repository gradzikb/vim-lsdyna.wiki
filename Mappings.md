# Mappings
With Ls-Dyna VIM plugin you can use following mappings:

| Mapping    | Command                          |
|:----------:|:---------------------------------|
| `]]`       | jump to next Ls-Dyna keyword     |
| `[[`       | jump to previous Ls-Dyna keyword |
| `ALT-c`    | comment/uncomment current line   |
| `\c`       | insert empty comment line below  |
| `\0`       | insert separator with title      |
| `\1`       | insert separator line type 1     |
| `\2`       | insert separator line type 2     |
| `\3`       | insert separator line type 3     |

## Mappings guide
Most of mappings are two keys and start with `<localleader>` key (by default `\` key).
To change `<localleader>` please use command `let maplocalleader = ','` with your vimrc file.
Now you can use `,c` instead `\c`.

All mappings insert a text below current line. You can insert the same text above with the mapping + `Shift`.

Sometimes mappings of meta keys like `Alt-c` does not work. In this case you can use `Ctrl-c` instead.

## Separators
Title separator
```
$-------------------------------------------------------------------------------
$    TITLE
$-------------------------------------------------------------------------------
```

Separator line type 1

`$-------------------------------------------------------------------------------`

Separator line type 2

`$-------10--------20--------30--------40--------50--------60--------70--------80`

Separator line type 3

`$--------|---------|---------|---------|---------|---------|---------|---------|`

