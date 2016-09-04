*If this is your first time here, navigate back to the [[home|Home]] page.*

-----

# Writing a secure WebSocket client

**Read** this tutorial if:

- You want to write a WebSocket client
- You love me

**Skip** this tutorial if:

- You don't want to write a secure WebSocket client
- You love me not

-----

Welcome back! As a refresher, last time we checked out the `04` branch of this repo and played Type Tetris until our monads were sufficiently unlifted.

Here's what we came up with:

```haskell
unliftIO :: Slacky (Slacky a -> IO a)
unliftIO = Slacky (\g -> pure (\m -> runSlacky m g))
```

With this, we were able to define "lifted" versions of operations that operate in raw IO. For example, `catch`:

```haskell
catch :: Exception e => IO a -> (e -> IO a) -> IO a

liftedCatch :: Exception e => Slacky a -> (e -> Slacky a) -> Slacky a
liftedCatch m k = do
  unlift <- unliftIO
  liftIO (catch (unlift m) (\e -> unlift (k e)))
```

Yay! This do-si-do allows us to do slacky things (like logging) all over our application, including inside callbacks to such control operations.

-----

## More exception handling

You should be familiar with the `bracket` operation from reading the `Control.Exception` documentation some moons ago.

```haskell
bracket :: IO a -> (a -> IO b) -> (a -> IO c) -> IO c
```

`bracket acquire release inner` will call `inner`, providing it the resource acquired by `acquire`, and after `inner` finishes (either by returning naturally, throwing a synchronous exception, or being thrown an asynchronous exception), `release` will be called (to completion, with exceptions masked).

Have a go at implementing a lifted version of bracket, which we'll need for the upcoming challenge.

```haskell
liftedBracket :: Slacky a -> (a -> Slacky b) -> (a -> Slacky c) -> Slacky c
```

## **STOP!** Divert your eyes! The solution is below! Like, RIGHT BELOW!

Did you get it?

```haskell
liftedBracket :: Slacky a -> (a -> Slacky b) -> (a -> Slacky c) -> Slacky c
liftedBracket acquire release inner = do
  unliftA <- unliftIO
  unliftB <- unliftIO
  unliftC <- unliftIO
  liftIO (bracket (unliftA acquire) (\a -> unliftB (release a)) (\a -> unliftC (inner a)))
```

Not the most elegant thing in the world, but eh. We needed three separate calls to `unliftIO` because we needed three differently-typed versions of the `Slacky x -> IO x` action that it returns: one for each of `a`, `b`, and `c`. It'd be nice if we could return a polymorphic function, but that would be a so-called impredicative type, which is currently unsupported in GHC.

There's a workaround that I won't get into here, but check out [`monad-unlift`](https://www.stackage.org/package/monad-unlift) for the real-world solution to this general concept.

-----

## wssup

Okay, in today's tutorial we'll make a connection to the host/port/path that we got back from calling the `rtm.start` API method. Well, actually, we only parsed out the host and path, because it's a `wss://` endpoint on port 443. After connecting successfully, we'll simply log everything we receive from the connection, forever.

I'll outline the basic steps, but hopefully you're at the point where you can add libraries as dependencies, read their documentation, and connect little functions together all on your own.

First, we'll use the [`websockets`](https://www.stackage.org/package/websockets) library for implementing WebSockets protocol. Have a glance at the documentation.

Unfortunately, it doesn't support `wss` out of the box, that is, you'll have to initiate a TLS handshake yourself. For that, we'll use the [`connection`](https://www.stackage.org/package/connection) library.

With _this_ library, we'll initialize a connection over TLS to the Slack endpoint, then create a WebSocket [`Stream`](https://www.stackage.org/haddock/lts-6.11/websockets-0.9.7.0/Network-WebSockets-Stream.html), then make a WebSocket client using `runClientWithStream`.

We should be careful to set up these abstractions with appropriate exception handling (aka `liftedBracket`) so that their respective teardown functions are always called. Don't be afraid to log liberally - it's why we went through all the trouble to instrument this logging framework, after all. 

If you think you're ready, skip to the challenge below. If you want a couple more pointers, keep reading...

-----

One difficulty is acquiring each connection in an exception-safe way. This should be done with a nested bracket, as in (pseudo-code):

```haskell
bracket makeConnection closeConnection (\conn ->
  bracket makeStream closeStream (\stream ->
    runClientWithStream stream ...))
```

We _definitely_ don't want to acquire both resources in a single bracket, because if an exception is thrown after acquiring the first but not the second, the first's cleanup action will not be called.

A second difficulty is actually initializing the WebSocket stream given a Connection. We have these functions to work with:

```haskell
-- Throws an isEOFError IOError when there's no more data.
connectionGetChunk :: Connection -> IO ByteString

connectionPut :: Connection -> ByteString -> IO ()

makeStream :: IO (Maybe ByteString) -> (Maybe LByteString -> IO ()) -> IO Stream
```

So, for reading bytes, one API uses synchronous exceptions to indicate EOF, while the other uses Maybe. We'll want to catch _only the exception we expect_ from `connectionGetChunk` and convert it to a Nothing. Otherwise, if any exceptions are thrown, we want to propagate them. Here's a small snippet that may help:

```haskell
catchEOF :: IO a -> (IOError -> IO a) -> IO a
catchEOF m k = 
  catchIOError m (\e ->
    if isEOFError e
      then k e
      else throwIO e)
```

For writing bytes, one API uses strict ByteStrings and the other uses lazy ones. We'll convert between the two using `Data.ByteString.Lazy.toStrict`.

Have fun you crazy kid you!

-----

## The challenge

Check out the `05` branch of this repository and implement all of the missing functionality. Most of it is in `Main.hs`.

You'll notice I left a lot more out this time. Pulling in new dependencies, adding imports, and all that is on you!

## The solution

If you're stuck, contact me via email at my full name (GitHub username) at gmail.com. I'll read and respond to everything.

Then, check out the `05-solution` branch to compare your solution to mine.

-----

Next week, more!