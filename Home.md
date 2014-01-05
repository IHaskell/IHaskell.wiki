# Using IHaskell

## Directories
IHaskell looks for notebook files (with the extension .ipynb) in `~/.ihaskell/notebooks` by default. You can change that via `ihaskell notebook --serve=directory` or equivalent `ihaskell notebook -s directory`.

The working directory of the scripts defaults to wherever you're running the ipython instance from. You can change that via `:!cd my_new_dir`.

## Shelling out
You can run simple shell commands with `:!cmd`, for example `:!cd /`. The shell is persistent (ie. if you `cd` somewhere in one cell, and `ls` in the next, it will be in the directory you went to). 

If you want to include values from Haskell, you can do one of:

```haskell
_ <- [myQQ| blah
    blah
    blah |] -- calls quoteExp myQQ
```

or

```haskell
[myQQ| blah
    blah
    blah |] -- calls quoteDec myQQ?
```


## In-notebook settings:

### Enable/disable GHC extensions
Example: `:extension DataKinds NoExtendedDefaultRules`

### :set [no-]show-types
Default off. Shows types of return values (similar to `:set +t` in GHCi).

![](http://i.imgur.com/zSwrfbG.png)

### :set [no-]lint
Default on. Uses HLint to show suggestions for improvements.

![](http://i.imgur.com/NAOtNBY.png)

### :set [no-]svg
Default on. Images from supporting libraries (such as `Chart` and `Diagrams`) are shown as SVG in the notebook. SVG images cannot at the moment be resized by the user clicking an dragging on a handle. When `no-svg` is set, displays use PNG instead, which can be resized in the notebook.

### :set [no-]show-errors
Default off. By default, errors due to evaluating expressions that don't have a `Show` instance are displayed as an `unshowable` button:
[](http://i.imgur.com/tV1bwju.png)
When clicked, it displays the whole `Show` error message.

To disable this and just show the error message by default (no button), use `:set show-errors`.
