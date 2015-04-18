# Purpose

While developing an Angular 2 Dart app, the framework uses reflection via [dart:mirrors][] to enable dependency injection and template binding among other features. This is convenient, but comes at the cost of slower execution and greatly increased deployed code size.

The Transformer is designed to analyze your Angular 2 Dart app and generate static code to replace the use of `dart:mirrors`, increasing speed and reducing code size. See the [Design Doc][] for more information.

# Using the transformer

See [Assets and Transformers][] for general information on transformers.

## Setup

1. Declare in your `pubspec.yaml` file that your application uses the `angular2` transformer
2. Provide the transformer with one or more `entry_points`
3. (Optional) Provide the transformer with one or more `reflection_entry_points`

`entry_points` are the file(s) where you call Angular 2's `bootstrap` method.

`reflection_entry_points` are the file(s) where you create your `ReflectionCapabilities`. See `examples/src/hello_world` for an example. If you create `ReflectionCapabilities` in the same file where you call `bootstrap`, this information can be omitted.

### Dependencies

If you depend on `@Injectable` objects defined in other packages, those packages must also declare that they use the `angular2` transformer. Note that all Angular 2 `Directive`s are `@Injectable` objects.

Your dependencies do not need to declare any `entry_points` or `reflection_entry_points`.

## Running pub

You can now run `pub serve` or `pub build` to see the transformer in action. In short, it will:

* Create `.ng_deps.dart` files defining `initReflector` methods
* Remove the framework's use of `dart:mirrors`
* Inject code to call the generated `initReflector` methods

See the [Design Doc][] for details.

[Assets and Transformers]: https://www.dartlang.org/tools/pub/assets-and-transformers.html
[dart:mirrors]: https://www.dartlang.org/articles/reflection-with-mirrors/
[Design Doc]: https://docs.google.com/document/d/1Oe7m96QnOrilxpH1B5o9G_PnfBGovhH-n_o7RU6LYII/edit#heading=h.8kxtxfm4leo6