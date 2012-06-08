This page describes how to get started serving Elm code with a Yesod backend.

The first thing you'll need is the `elm-yesod` package which makes it possible to embed Elm in Yesod idiomatically:

    cabal install elm-yesod

This package allows you to write Elm code within Haskell programs with QuasiQuoting. It also allows you to serve `.elm` files with minimal effort. This is best illustrated with our [example server](https://github.com/evancz/Elm/blob/master/Examples/elm-yesod/Main.hs) to see it all come together.