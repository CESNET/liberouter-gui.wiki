# Introduction

Your backend scripts can use `*.ini` files and lgui provides you with API to do it. `*.ini` files look like this:
```ini
[section-name]
key=value
key=value ; use semicolon for comments
```

# API Support

Let's say you have a `config.ini` placed in the same folder as your `__init__.py`. You need to do following things in your `__init__.py`:
```py
from liberouterapi import config

config.load(path = __path__[0] + '/config.ini')
```

`config` is a global object which you can use to load and read your data.

# Reading Data

Once your config is loaded into the global object, you can use the following syntax to read data from it:
```py
# If 'key' is not found, config returns 'default-value'
value = config['section-name'].get('key', 'default-value')

# You can also use dynamic type cast
value = config['section-name'].getboolean('single_machine', True)
```

Internally, config object uses configparser. You might want to read the [docs](https://docs.python.org/3/library/configparser.html) for more details, but the most important things to know are that fallback values are optional and you have methods `get`, `getboolean`, `getint` and `getfloat` at your disposal for reading data.