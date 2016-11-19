## Install

```bash
npm i -g bili
```

## Options

```bash
$ bili -h
```

In fact all options in [JavaScript API](https://github.com/universe-denpa/bili/wiki/JavaScript-API) are available in command-line, except for those you need to use javascript to describe.

## Examples

### Generate `umd` format bundle and compressed file.

```bash
# entry is src/index.js, dest dir is dist/
bili --format umd --compress
# it writes dist/index.js dist/index.min.js dist/index.min.js.map 
```

### Generate `umd` format bundle with custom module name:

```bash
# eg, for a library like Vue.js
bili --format umd --module-name Vue
# it writes dist/vue.js
# and window.Vue is available
```

### Generate `commonjs` and `umd` and `umd-compress` files:

```bash
bili --format cjs --format umd --compress --module-name Vue
```