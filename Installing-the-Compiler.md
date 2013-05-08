Download the [Haskell Platform 2012.2.0.0](http://hackage.haskell.org/platform/) then run:

```bash
cabal update
cabal install elm
```

### Notes:

You may need to add `/home/evan/.cabal/bin` to your PATH to run `elm`. Your user name is probably not `evan` though, so switch it out to be your user name :)

Elm definitely works with version 7.4 of the Haskell compiler (GHC 7.4)
which is bundled with version 2012.2.0.0 of the Haskell Platform.