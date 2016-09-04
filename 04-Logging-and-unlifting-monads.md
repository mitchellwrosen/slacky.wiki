*If this is your first time here, navigate back to the [[home|Home]] page.*

-----

# Logging and unlifting monads

**Read** this tutorial if:

- You debug with `putStrLn`

**Skip** this tutorial if:

- You already know how to `monad-control`, `monad-unlift`, `monad-zimbabwe`...

-----

Welcome back! As a refresher, last time we checked out the `03` branch of this repo and... apparently wrote a letter to a man named "Jason Parser"? Huh. See [[the previous post|03 Parsing JSON and catching exceptions]] if you missed it.

## Logging

This time, we are going to take a quick detour and instrument our app with logging. That way, as we continue to pile on code, we'll at least have a rickety, inflexible logging framework that unnecessarily complicates our architecture!

The simplest way to "log" things in Haskell is to use [`Debug.Trace`](https://hackage.haskell.org/package/base-4.9.0.0/docs/Debug-Trace.html). It's for quick-and-dirty debugging, and works in pure code!

When you're in `IO`, the next-simplest way to log is to just use `putStrLn` or `hPutStrLn stderr` to print messages to stdout or stderr, respectively.

Beyond that, you may want your log messages to contain source location information, which requires Template Haskell. You may want richly structured log messages amenable to smart searching. You may wish to buffer logged messages in user space and only flush every N bytes or M seconds. You may wish to log to a remote server, or to multiple disks or locations. There are many logging frameworks already on Hackage that attempt to solve one or more of the above problems!

For our purposes, `putStrLn`-debugging is close to ideal. Keeps the types simple, easy to read, what more could you want? However, we eventually may want to daemonize our little chat server, which typically means we want to use a system logger like `syslog` rather than directly write to some file descriptors.

In short, instead of logging with functions such as

```haskell
putStrLn :: String -> IO ()
```

we'd rather use something like

```haskell
logStr :: String -> SomeMonad ()
```

where `SomeMonad` is capable of both `IO` _and_ logging messages to some unspecified location, which can ultimately be controlled by command-line flags or some such.

Now, even with this very simplified view of a proper logging monad, we still have a choice between using a concrete, opaque type-synonym (as above), or using `mtl`-style effect-typeclasses that constrain the type of effects a computation can perform:

```haskell
logStr :: (MonadIO m, MonadLog m) => String -> m ()
```

There are many benefits to the `mtl`-style. Chiefly, the concrete type chosen by the caller can be swapped out for some other concrete type that satisfies the same interface (set of typeclasses) without refactoring any of the code or type signatures.

However, I happen to have a magic ball in my pants. When I shake it, a plastic decahedron encased within rotates about, suspended in a black liquid. Its movement retards, and when it becomes sufficiently still it rises towards the edge of the sphere, whereupon I peer inside through a small, transparent, circular sheet of polyethylene; a message is engraved upon the exposed face. It reads, "Logging and performing IO are likely to be the only effects your simple application will ever need. Don't bother with the mtl-style of composing effectful computations. Instead, create a concrete, opaque newtype capable of performing the two aforementioned effects. This will greatly simplify your code."

That's some remarkably relevant advice. Thanks, magic 8 ball!

-----

Let's call our monad `Slacky`. It can log and it can do IO. Here's its definition:

```haskell
data Severity = Debug | Info | Warning | Error

type LogFunction = Severity -> Text -> IO ()

newtype Slacky a = Slacky { runSlacky :: LogFunction -> IO a }
```

If you're familiar with the Reader monad, this will look like a Reader monad with a logging function in its environment. If you're not, this reads simply as a function that, when given a logging function, returns an IO computation.

We'll hide its `runSlacky` deconstructor and instead expose a simple API for "running" the monad:

```haskell
runSlackyStdout :: Severity -> Slacky a -> IO a
runSlackyStderr :: Severity -> Slacky a -> IO a
```

These function will run the given `Slacky a` computation, logging all messages at or above the given `Severity` to `stdout` or `stderr`. Simple! We've rebuilt the functionality of `hPutStrLn`.

We'll also need a way of running raw IO actions in `Slacky`, so we'll make `Slacky` an instance of `MonadIO`:

```haskell
instance MonadIO Slacky where
  liftIO :: IO a -> Slacky a
  liftIO = ...
```

Next, we'll write an API for actually logging messages:

```haskell
logDebug   :: Text -> Slacky ()
logInfo    :: Text -> Slacky ()
logWarning :: Text -> Slacky ()
logError   :: Text -> Slacky ()
```

Couldn't be simpler! Couldn't get any more difficult!

-----

## Unlifting

I lied, it can get more difficult. Consider the following snippet of code from the `03-solution` branch that calls `rtmStart` inside `catch`, handling any thrown exceptions gracefully:

```haskell
catch 
  (rtmStart token)
  (\e -> do
    hPutStrLn stderr (displayException (e :: SomeException))
    exitWith (ExitFailure 1)
```

We'd like to rip out this hard-coded `hPutStrLn stderr` and replace it with a more general logging function from our new API. Problem is, our logging functions are in the `Slacky` monad, yet look at the type of `catch`!

```haskell
catch :: Exception e => IO a -> (e -> IO a) -> IO a
```

If we do any `Slacky` things in the callback, like `logError`, then we'll get a type error if we provide this callback to `catch`. Yet, we're also unable to re-implement `catch` in a more general way, as it's a third-party library function and we don't have access to the source code.

We need to build a "lifted" catch:

```haskell
liftedCatch :: Exception e => Slacky a -> (e -> Slacky a) -> Slacky a
```

### **STOP!** Ponder this for a while. 

Is it possible to write such a `liftedCatch` in terms of `catch`? How exactly would it work? What if `Slacky` wasn't an opaque newtype, but rather just a higher-order function? Do you therefore need access to the internal newtype wrapper and unwrapper, or not?

Or, is it impossible? If so, why? Specifically what qualities of the `catch` function or the `Slacky` monad definition make it so?

Mess around with this for a while before going on to the challenge, because therein all of your questions will be answered (in the form of a question).

### **STOP** Keep pondering. Go walk around outside and ponder some more. Close your eyes. Breathe. Open your eyes and go find a park. Sit down in the dirt and stain your pants. Ponder there. Keep pondering while you stop by the mall on your way back to buy a new pair of pants.

Once you're done pondering the existence or non-existence of this hypothetical `catch` function that works in the `Slacky` monad, continue.

-----

## The challenge

Check out the `04` branch of this repo and poke around the `Slacky.Monad` module. Implement its `Functor`, `Monad`, and `MonadIO` instances, then implement its API. Also, poke around the updated `Slacky.Prelude` while you're at it.

Then, head over to `Main.hs` and re-jigger it to be in `Slacky` instead of `IO`. At the top level, configure the app to log to `stderr` with a threshold of `Debug` (log all messages).

Replace **all** calls to `hPutStrLn`, `putStrLn`, `hPrint`, etc. with equivalent calls using our new logging framework!

## The solution

If you're stuck, contact me via email at my full name (GitHub username) at gmail.com. I'll read and respond to everything.

Then, check out the `04-solution` branch to compare your solution to mine.

-----

[[Onward!|05 Writing a secure WebSocket client]]