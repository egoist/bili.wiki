By default Bili uses `buble` to compile ESnext code down to ES5, but you can use any rollup plugin to compile, for example we can use `babel`:

```js
module.exports = {
  jsCompiler: require('rollup-plugin-babel')({
    preset: [['es2015', {module: false}]]
  })
}
```

If you are using the default compiler which is `buble`, [check out all its options](https://github.com/universe-denpa/bili/wiki/JavaScript-API#buble).