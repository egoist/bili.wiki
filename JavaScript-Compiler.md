By default Bili uses `buble` to compile ESnext code down to ES5, but you can use any rollup plugin to compile, for example we can use `babel`:

```js
module.exports = {
  js: 'babel',
  // and optionally set its options
  babel: {
    presets: [['es2015', {modules: false}]]
  }
}
```

Then it will resolve `rollup-plugin-babel` from current working directory.

If you are using the default compiler which is `buble`, [check out all its options](https://github.com/universe-denpa/bili/wiki/JavaScript-API#buble).