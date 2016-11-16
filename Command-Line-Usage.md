## Install

```bash
npm i -g bili
```

## Options

```bash
$ bili -h

--watch, -w         Enable file watcher for incremental builds
--name, -n          Filename of bundled file, no extenstion and format suffix
--out-dir, -d       The directory to dest files
--format            Bundle format, cjs/umd
--module-name       UMD module name, required in `--format` umd
--map               Source map value, can be a boolean or `inline`
--compress          Generate an extra compressed file suffixed with `.min` and sourcemap
--skip              Exclude specfic modules in node_modules dir from bundled file
--jsnext            Respect jsnext field in package.json as resolving node_modules
--alias             Add alias option
--replace           Add replace option
--exports           Specific what export mode to use
--version, -v       Output version
--help, -h          Output help (You are here!)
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