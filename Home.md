# Exemplary IHaskell Notebooks

- [CaffeGraph Demo](http://nbviewer.ipython.org/gist/anonymous/115cc761db1a0d290726)<br>
  a Haskell DSL for deep learning networks
- [Haskell and cosmology](http://nbviewer.ipython.org/github/houshuang/astro-haskell/blob/stian/notebooks/angular%20diameter%20distance.ipynb)<br>
  Using units and dimensions in a type-checked fashion, also some graphs
- [Homophony groups](http://nbviewer.ipython.org/github/gibiansky/blog/blob/master/posts/homophony-groups/post.ipynb)
- [Arrays and imperative programming](http://nbviewer.ipython.org/github/Tweety-FER/puh-ta/blob/master/ArraysAndImperative.ipynb)
- [Parsec](http://nbviewer.ipython.org/github/Tweety-FER/puh-ta/blob/master/Parsec.ipynb)
- [Copy/Paste puzzle](http://nbviewer.ipython.org/github/rampion/CopyPastePuzzle/blob/48601b6c7fa65039d6412db6551d0367cbc7bb9a/CopyPastePuzzle.ipynb)
- [Understanding Applicative](http://nbviewer.ipython.org/github/Tweety-FER/puh-ta/blob/5ac9cb89063ec02905562c85f58669ef59786d7a/Applicative.ipynb)
- [Finger trees](http://nbviewer.ipython.org/github/gibiansky/blog/blob/6e66741a7b53c535c2019e786173dd4e3b15a0c7/posts/finger-trees/files/Finger-Trees.ipynb)
- [Functional images](http://nbviewer.ipython.org/github/hansroland/FunctionalImages/blob/master/notebooks/FunctionalImages.ipynb)
- [K corrections](http://nbviewer.ipython.org/github/DougBurke/astro-haskell/blob/master/finished/k%20corrections%20with%20a%20dimensional%20twist.ipynb)
- [Approximation theory and Chebyshev polynomials](https://nbviewer.org/urls/codeberg.org/sheaf/chebyshev-talk/raw/branch/master/chebyshev.ipynb)

# Using IHaskell

## IPython
IHaskell is based upon the IPython architecture and frontend, so learning about that will help. You can write your own extensions using the IPython javascript API, for instance. Use `h` to learn more about the modal interface IHaskell/IPython provides.

IHaskell adds a few features on top of the IPython frontends, such as automatic character concealing (typing `->` yields an arrow) and input cell folding (via the left and right arrow keys, or the buttons). If input cell folding isn't showing up, you can explicitly enable it via the "Cell Toolbar" (select 'Hiding').

## Directories
IHaskell looks for notebook files (with the extension .ipynb) in `~/.ihaskell/notebooks` by default. You can change that via `ihaskell notebook --serve=directory` or equivalent `ihaskell notebook -s directory`.

The working directory of the scripts defaults to wherever you're running the ipython instance from. You can change that via `:!cd my_new_dir`.

## Shelling out
You can run simple shell commands with `:!cmd`, for example `:!cd /`. The shell is persistent (ie. if you `cd` somewhere in one cell, and `ls` in the next, it will be in the directory you went to). 

If you want to include values from Haskell, you can use a quasiquoter (via `:set -XQuasiQuotes`). For instance, using `System.ShQQ`, you could write something like
```haskell
let x = "foo bar" in [sh| cat $x |]
```

## IHaskell Directives

Many of the directives are shared with GHCi for the sake of convenience, though they do *not* necessarily behave in the exact same ways.

### :set, :ext, :opt
Use `:set` to set flags (like GHCi `set`) and `:ext` to enable or disable extensions. (See below for more detail). `:opt` can be used to set IHaskell-specific options, such as `:set no-pager`.

### :type
`:type` or `:t` is similar to that in GHCi, and shows the type of an expression.

### :kind
`:kind` or `:k` is similar to that in GHCi, and shows the kind of a type. However, `:kind!` is not available at the moment; file an issue if that is important to you.

## In-notebook settings:

### Enable/disable GHC extensions
Example: `:extension DataKinds NoExtendedDefaultRules`
Alternative: `:set -XDataKinds -XNoExtendedDefaultRules`

### Set Dynamic flags
You can use `:set` in a similar manner to GHCi, e.g., `set -XDataKinds`.

### :opt [no-]show-types
Default off. Shows types of return values (similar to `:set +t` in GHCi).

### :opt [no-]lint
Default on. Uses HLint to show suggestions for improvements.

### :opt [no-]svg
Default on. Images from supporting libraries (such as `Chart` and `Diagrams`) are shown as SVG in the notebook. SVG images cannot at the moment be resized by the user clicking an dragging on a handle. When `no-svg` is set, displays use PNG instead, which can be resized in the notebook.

### :opt [no-]show-errors
Default off. By default, errors due to evaluating expressions that don't have a `Show` instance are displayed as an `unshowable` button:
[](http://i.imgur.com/tV1bwju.png)
When clicked, it displays the whole `Show` error message.

To disable this and just show the error message by default (no button), use `:opt show-errors`.

### :opt [no-]pager
Default on. By default, things such as `:info` and `:doc` go to the IPython pager. However, if you'd like them to persist, you can instead direct them into the output area of the cell via `:opt no-pager`.