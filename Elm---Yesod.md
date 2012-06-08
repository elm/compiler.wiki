This page describes how to get started serving Elm code with a Yesod backend.

The first thing you'll need is the `elm-yesod` package which makes it possible to embed Elm in Yesod idiomatically:

    cabal install elm-yesod

This package allows you to write Elm code within Haskell programs with QuasiQuoting. For instance, we can write a full Elm program as follows:

    getShapesR :: Handler RepHtml
    getShapesR =
        defaultLayout $ do
          setTitle "Simple shapes"
          toWidget [elm|
    main = lift asText Mouse.position
    |]

    instance YesodElm ElmTest where
      urlElmJs _ = Right $ "http://f.cl.ly/items/2e3Z3r3v29263U393c3x/elm-min.js"

Now that you have seen the basic building blocks, check out this [example application](https://github.com/evancz/Elm/blob/master/Examples/elm-yesod/Main.hs) to see it all come together.