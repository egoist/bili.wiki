Bili supports 3 kinds of configuration file, `.bilirc`, `package.json` or even `bili.config.js`.

These three files will be checked in `bili.config.js > .bilirc > package.json` order and loaded automatically if one of them exists.

## .bilirc

It's a simple json file with your options there, like:

```json
{
  "entry": "./src/index.ts"
}
```

## package.json

Similar to `.bilirc`, but options lie under key `bili`:

```json
{
  "bili": {
    "jsCompiler": "typescript"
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