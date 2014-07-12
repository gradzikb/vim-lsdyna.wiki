# Mappings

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


Most of mappings are two keys and start with `<localleader>` key.
By default it is `\` key.

You can change `<localleader>` with command: `let maplocalleader = ','`.

Now you can use `,c` instead `\c`.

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

