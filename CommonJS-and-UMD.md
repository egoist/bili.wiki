You might wonder why we need CommonJS while UMD is good enough for both Node.js and Browser environment.

The reason is in UMD mode we will bundle dependencies together with your library code, which is good for using in Browser. But we treat them as external dependencies in CommonJS mode, thus your bundle can be very small.

So the final solution is, if you do wanna use your library in Browser directly, you can:

```js
bili --format cjs --format umd --module-name MyLib
```

Then you have `./dist/my-lib.common.js` and `./dist/my-lib.js`, set `main` field in `package.json` to `./dist/my-lib.common.js` and use `<script src="https://unpkg.com/my-lib/dist/my-lib.js"></script>` if you need a CDN version.