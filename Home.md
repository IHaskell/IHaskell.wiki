# Using IHaskell

## Directories
IHaskell looks for notebook files (with the extension .ipynb) in `~/.ihaskell/notebooks` by default. You can change that via `ihaskell notebook --serve=directory` or `ihaskell notebook -s directory`.

The working directory of the scripts defaults to wherever you're running the ipython instance from. You can change that via `:!cd my_new_dir`.

## In-notebook settings:

### Enable/disable GHC extensions
Example: `:extension DataKinds NoExtendedDefaultRules`

### :set [no-]show-types
Default off. Shows types of return values (similar to :set +t in ghci)

![](http://i.imgur.com/zSwrfbG.png)

### :set [no-]lint
Default on, uses HLint to show suggestions for improvements.

![](http://i.imgur.com/NAOtNBY.png)

### :set [no-]svg
Default on, images shown as SVG (cannot be resized). 

### :set [no-]show-errors
Default off, currently not used?