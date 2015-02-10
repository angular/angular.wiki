Modules to publish for now:
- `modules/angular2` and `modules/rtts_assert`

Publish into existing npm packages with version number starting with `2.0.0...`:
- `angular`
- `rtts-assert`

Steps:

1. `gulp build`
2. remove `dist/js/{dev|prod}/es6/test`
3. publish `dist/js/prod/es6` to npm under the default tag `latest`
4. publish `dist/js/dev/es6` to npm under the tag `dev`


Links:
- [npm publish](https://docs.npmjs.com/cli/publish)