This page describes how to get started serving Elm code with a Yesod backend.

The first thing you'll need is the `elm-yesod` package which makes it possible to embed Elm in Yesod idiomatically:

    cabal install elm-yesod

This package allows you to write Elm code within Haskell programs with QuasiQuoting. It also allows you to serve `.elm` files with minimal effort. This is best illustrated with our [example server](https://github.com/evancz/Elm/blob/master/Examples/elm-yesod/).

To get this up and running on your machine, download the Elm project [here](https://github.com/evancz/Elm/downloads). After downloading and decompressing, navigate to the `Examples/elm-yesod/` directory which should contain the example Yesod code in `Main.hs`. Start your server with:

    runhaskell Main.hs

Then navigate to [localhost:3000](http://localhost:3000/) to see your website (Elm frontend with Yesod backend). The `Main.hs` file shows all of the functionality of `elm-yesod` with comments along the way.