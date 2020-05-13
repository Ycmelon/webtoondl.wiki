# webtoondl download

Downloads and outputs comics from given source and series.

```
python main.py download source series [--range_start value] [--range_end value]
```

## Parameters

### `source`

A supported source ([list of supported sources](https://github.com/Ycmelon/webtoondl/wiki#sources))

### `series`

Series name/number for the source (details about series names/numbers in their respective wiki pages)

## Options

### `--range_start`

_Default: `start`/`1`_

Start of range to download

### `--range_end`

_Default: `end`_

End of range to download

### `--output_format`

_Default: `combined`_

Options:

- `combined`

### `--output_folder`

_Default: `./downloads`_