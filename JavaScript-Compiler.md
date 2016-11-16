By default Bili uses `buble` to compile ESnext code down to ES5, but you can use any rollup plugin to compile, for example we can use `babel`:

```js
module.exports = {
  jsCompiler: require('rollup-plugin-babel')({
    preset: [['es2015', {module: false}]]
  })
}
```