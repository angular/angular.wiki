# Purpose

While developing an Angular 2 Dart app, the framework uses reflection via [dart:mirrors][] to enable dependency injection and template binding among other features. This is convenient, but comes at the cost of slower execution and greatly increased deployed code size.

The Transformer is designed to analyze your Angular 2 Dart app and generate static code to replace the use of `dart:mirrors`, increasing speed and reducing code size. See the [Design Doc][] for more information.

# Using the transformer

See [Assets and Transformers][] for general information on transformers.

## Setup

### Your project's pubspec
1. Declare in your `pubspec.yaml` file that your application uses the `angular2` transformer
2. Provide the transformer with one or more `entry_points`
3. (Optional Steps)
    1. Provide one or more `reflection_entry_points`
    2. Provide one or more `custom_annotations`

#### entry_points
`entry_points` are the file(s) where you call Angular 2's `bootstrap` method.

#### reflection_entry_points
`reflection_entry_points` are the file(s) where you create your `ReflectionCapabilities`. See `examples/src/hello_world` for an example. If you create `ReflectionCapabilities` in the same file where you call `bootstrap`, this information can be omitted.

#### generate_change_detectors
This allows you to specify whether change detectors are generated for your `Component`s. Change detectors offer better performance but are still young and may cause issues. Set this to `false` to always use `DynamicChangeDetector`s.

#### custom_annotations
`custom_annotations` are custom classes that you define which extend the built in Angular annotation classes (such as `@Component` and `@Injectable`). In order for the transformer to discover these you must list them in your transformer, below is an example:

```dart
transformers:
- angular:
    custom_annotations:
      - name: MyComponent # The name of the class.
        import: 'package:my_package/my_component.dart' # The import that defines the class.
        superClass: Component # The class that this class extends.
```

### Dependencies

If you depend on `@Injectable` objects defined in other packages, those packages must also declare that they use the `angular2` transformer. Note that all Angular 2 `Directive`s are `@Injectable` objects.

Omitting the transformer in your dependencies results in errors like the following when running transformed code:

```error
Cannot find reflection information on <@Injectable Type>
```

Your dependencies do not need to declare any `entry_points` or `reflection_entry_points`.

## Running pub

You can now run `pub serve` or `pub build` to see the transformer in action. In short, it will:

* Create `.ng_deps.dart` files defining `initReflector` methods
* Remove the framework's use of `dart:mirrors`
* Inject code to call the generated `initReflector` methods

See the [Design Doc][] for details.

# Debugging & Filing Issues

## Troubleshooting

### "Cannot find reflection information on &lt;Type&gt;" errors in transformed output

See [Dependencies](#Dependencies)

## Transformer debug parameters:
You can add these parameters alongside `entry_points` and `reflection_entry_points` in your `pubspec.yaml` file.

- `mirror_mode`, defaults to `none`.
    - `debug`: Allow reflective access, but log a message if it is used
    - `none`: Deny reflective access, `throw` if it is used
    - `verbose`: Allow reflective access, log a stack trace if it is used
- `init_reflector`, boolean, defaults to `true`. Whether to create calls to our generated `initReflector` code.

Using `mirror_mode: debug` or `verbose` allows you to run your application with reflective access but see where it is used. When filing a bug against the transformer relating to missing static registration code, it helps to include the information printed by `mirror_mode: verbose`.


# Known Limitations

## Directive aliases

Directive aliases allow you to give a name to a list of directives that are commonly used together. For example:
```dart
const formDirectives = const [NgControlName, NgControlGroup, ...];
```

Then, they can be used where the list of directives was expected:
```dart
@View(...
    directives: const [ formDirectives, NgFor ])
class MyComponent {}
```

The Dart transformer supports a restricted syntax for directive aliases:
  * The value must be a const list. This is because the value will be used within annotations, so they must always be const.
  * They must be defined as a top-level const variable. In particular, static fields are not supported.
  * All entries in the list must be un-prefixed type literals. Support for prefixes is possible, but not implemented (see [issue #3232][issue3232]).

[Assets and Transformers]: https://www.dartlang.org/tools/pub/assets-and-transformers.html
[dart:mirrors]: https://www.dartlang.org/articles/reflection-with-mirrors/
[Design Doc]: https://docs.google.com/document/d/1Oe7m96QnOrilxpH1B5o9G_PnfBGovhH-n_o7RU6LYII/edit#heading=h.8kxtxfm4leo6
[issue3232]:https://github.com/angular/angular/issues/3232