Downloads and outputs comics from given source and series.

```
python main.py download <source> <series> [--range_start=<value>] [--range_end=<value>]
```

## Parameters

### `source`

A supported source ([list of supported sources](https://github.com/Ycmelon/webtoondl/wiki#sources))

### `series`

Series name/number for the source (details in their respective wiki pages)

## Options

### `--range_start`

> Default: `start`/`1`

Start of range to download

### `--range_end`

> Default: `end`

End of range to download

### `--output_format`

> Default: `combined`

Options:

- `combined`

### `--output_folder`

> Default: `./downloads`

Output folder