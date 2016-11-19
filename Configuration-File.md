You can set options in `bili.config.js`.

You can also set options with `bili` field in `package.json`.

## package.json

Similar to `.bilirc`, but options lie under key `bili`:

```json
{
  "bili": {
    "format": "umd"
  }
}
```

## bili.config.js

Sometimes you need the power of JavaScript, so there `bili.config.js` is:

```js
module.exports = {
  jsCompiler: require('rollup-plugin-coffee-script')({})
}
```

If you want to set a different path to config file, use:

```bash
bili --config path/to/config.js
```