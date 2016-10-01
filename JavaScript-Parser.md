By default Bili uses `buble` to compile ESnext code down to ES5, but Bili also provides other built-in transpiler via plugin, like `babel` or `typescript`:

```bash
npm install -g bili-babel
```

```js
// .bilirc
{
  "jsCompiler": "babel",
  "babel": {} // babel options here
}
```

One step further, if you need a custom parser which is not provided as Bili plugin, you can directly use Rollup plugin. In this way, you'll need `bili.config.js`, since you need to require the module:

```js
module.exports = {
  jsCompiler: require('rollup-plugin-coffee-script')(options)
}
```