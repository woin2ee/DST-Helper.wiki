It defines architecture rules for consistent code style.

- ~When a `widget` needs a number of data to draw, use an object extending `ChangeNotifier` and define the name by `model`.~
- ~Do use `Provider` to propagate the `model` when it separates a widget.~
- ~The `model` of a `widget` should notify listeners _(use `notifyListeners` method)_ whenever its own values are changed.~
