This page is home to install instructions for all platforms that have a nice alternative to the platform agnostic way. If you add a new platform, be sure to update the central README to link to that subsection.

### Platform Agnostic
**Note for OS X 10.9 Maverics:** you must follow
[these directions](http://justtesting.org/post/64947952690/the-glasgow-haskell-compiler-ghc-on-os-x-10-9)
before continuing!

Download the [Haskell Platform 2012.2.0.0 or later](http://hackage.haskell.org/platform/).
Once the Haskell Platform is installed:

```bash
cabal update
cabal install elm
cabal install elm-server  # (Optional) For testing your code in a browser.
cabal install elm-repl    # (Optional) For experimenting with elm in a REPL.
cabal install elm-get     # (Optional) For sharing/using elm libraries.
```

You may need to add `/home/evan/.cabal/bin` to your PATH to run `elm`. Your user name is probably not `evan` though, so switch it out to be your user name :)

Elm definitely works with version 7.4 of the Haskell compiler (GHC 7.4)
which is bundled with version 2012.2.0.0 of the Haskell Platform.

### Arch Linux

It is _highly_ recommended that you first add `[haskell-core]` and `[haskell-happstack]`
to your `pacman.conf`. While the necessary dependencies are available in the AUR,
they are not updated as reliably as the above two repos. Add them as follows:

```
[haskell-core]
Server = http://xsounds.org/~haskell/core/$arch

[haskell-happstack]
Server = ftp://noaxiom.org/$repo/$arch
```
You may also need to add and install the maintainers' keys &mdash; see full instructions at 
[ArchHaskell](https://wiki.archlinux.org/index.php/ArchHaskell).

Then, simply install the appropriate packages from the AUR:

```sudo aura -A haskell-elm elm-server```

Naturally any package manager with AUR support will suffice. Optionally:

```sudo aura -A elm-repl elm-get```

`elm-repl` is for experimenting with Elm. `elm-get` is for downloading/publishing elm libraries.
Note that Arch users will not need to alter their PATH as mentioned above as Haskell libraries/executables will be properly placed automatically.