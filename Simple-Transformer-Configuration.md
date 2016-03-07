# Summary

This page describes how to use the "simple" Angular 2 Dart transformer. This transformer is intended for use in small projects. For large and more mature projects we recommend using "targeted" transformers.

See [Advanced Transformer Configuration][] for details on the targeted Angular 2 Dart transformers.

See [Angular 2 Dart Transformer][] for general information on transforming Angular 2 Dart code and debugging transformed code.

See [Assets and Transformers][] for general information on transformers.

# The Simple Transformer

### Function
The Angular 2 transformer processes all .dart and .css files in your app to generate smaller and faster code for deployment.

### Parameters

* [custom_annotations](https://github.com/angular/angular/wiki/Angular-2-Dart-Transformer#custom_annotations)
* [entry_points](https://github.com/angular/angular/wiki/Angular-2-Dart-Transformer#entry_points)
* [format_code](https://github.com/angular/angular/wiki/Angular-2-Dart-Transformer#format_code-default-false)
* [init_reflector](https://github.com/angular/angular/wiki/Angular-2-Dart-Transformer#transformer-debug-parameters)
* [mirror_mode](https://github.com/angular/angular/wiki/Angular-2-Dart-Transformer#transformer-debug-parameters)
* [platform_directives](https://github.com/angular/angular/wiki/Angular-2-Dart-Transformer#platform_directives)
* [platform_pipes](https://github.com/angular/angular/wiki/Angular-2-Dart-Transformer#platform_pipes)
* [reflect_properties_as_attributes](https://github.com/angular/angular/wiki/Angular-2-Dart-Transformer#reflect_properties_as_attributes-default-false)
* [resolved_identifiers](https://github.com/angular/angular/wiki/Angular-2-Dart-Transformer#resolved_identifiers)

### Usage Example
```yaml
name: my_angular2_app
dependencies:
  angular2: <version>
transformers:
- angular2:
    entry_points: [web/main.dart]
```

[Angular 2 Dart Transformer]: https://github.com/angular/angular/wiki/Angular-2-Dart-Transformer
[Assets and Transformers]: https://www.dartlang.org/tools/pub/assets-and-transformers.html
[Advanced Transformer Configuration]: https://github.com/angular/angular/wiki/Advanced-Transformer-Configuration