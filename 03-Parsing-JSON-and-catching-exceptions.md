*If this is your first time here, navigate back to the [[home|Home]] page.*

-----

# Parsing JSON and catching exceptions

**Read** this tutorial if:

- You want to practice parsing JSON
- You want to learn about Haskell exceptions

**Skip** this tutorial if:

- You have been there, done that, yo

-----

Welcome back! As a refresher, last time we checked out the `02` branch of this repo and got our GET on. See [[the previous post|02 Making an HTTP GET]] if you missed it.

So we've written a function to call the [rtm.start](https://api.slack.com/methods/rtm.start) method, and now we need to parse the JSON that it returns.

## Parsing JSON

Parsing in Haskell is quite simple. I usually use the [aeson](https://hackage.haskell.org/package/aeson-1.0.0.0/docs/Data-Aeson.html) library, which exposes a monadic `Parser` type and some top-level functions to run the parser.

### **STOP! Go read the [Data.Aeson](https://hackage.haskell.org/package/aeson-1.0.0.0/docs/Data-Aeson.html) from top to bottom. It contains a relatively comprehensive tutorial that I need not duplicate here.**

-----

Hopefully now you understand roughly how an `aeson` parser is written. For our purposes, we will need to parse the JSON returned by [rtm.start](https://api.slack.com/methods/rtm.start), but we don't actually care about every field. `aeson` makes it easy to only parse relevant fields and ignore everything else.

Let's go through the fields one by one.

- `ok: <bool>`

We need this! If we find `ok: false` is found (or if the `ok` key is missing entirely), our parser should fail.

- `url: <url>`

This contains the WebSockets url to connect to receive Slack messages and events. We obviously need this!

- `self: <some fields...>`

Don't need this.

- `team: <some fields...>`

Don't need this.

- `users: [ <user> ]`

Each Slack [user](https://api.slack.com/types/user) has an `id` field such as `"U023BECGF"`, and a human-readable `name` such as `"Big Hoss"` (sorry). We'll need to maintain a mapping from `id` to `name` for pretty-printing purposes, so we will need to parse each of these `user` structures.

However, there are a bunch of other fields we don't care about!

- `channels: [ <channel> ]`

Same as above, we will need to be able to look up a [channel](https://api.slack.com/types/channel)'s `name` given its `id`.

- `groups: [ <channel> ]`

Same as above. Oddly, a Slack [group](https://api.slack.com/types/group) appears to be essentially the same thing as a Slack channel. I was able to re-use the same Haskell type and everything parsed properly.

- `ims: [ <im> ]`

Similar to above, but each [im](https://api.slack.com/types/im) structure maps an `id` field to a user id field called `name`.

- `mpims: [ <mpim> ]`

If we don't pass the undocumented `mpim_aware` key to the `rtm.start` method, then apparently `mpim`s are also equivalent to groups.

That's all!

-----

## Catching exceptions

The other skill we must acquire before checking out the code is proper exception handling. 

In Haskell, a value of type `Int` is not _always_ a pure value - there may be an exception lurking within that is thrown when the value is forced! Behold:

```haskell
notAnInt :: Int
notAnInt = error "told you so"
```

Similarly, a value of type `IO Int` will not _always_ produce an `Int` when executed - sometimes it will thrown a synchronous exception! Behold:

```haskell
alsoNotAnInt :: IO Int
alsoNotAnInt = throwIO (TypeError "HA!")
```

And finally, your entire program is not quite as it seems because an asynchronous exception might be delivered to your thread at any time!

And really finally, not even proper asynchronous exception handling will save you from an unhandled POSIX signal!

And really, really finally, not even a properly installed signal handler will save you from the imminent heat death of the universe!

So you see, there are many things to consider when setting out to write safe Haskell code. Each interesting topic will (hopefully) be covered in sufficient detail when the time is right! But for now, we will assume a simplified view of the world in which the only way a function can go _wrong_ is by throwing a synchronous exception in the IO monad, which typically happens when "exceptional" circumstances arise, for some definition of exceptional.

For example, consider the type of `readFile` in the [System.IO](https://hackage.haskell.org/package/base-4.9.0.0/docs/System-IO.html) module in `base`:

```haskell
readFile :: FilePath -> IO String
```

This diseased type signature is suffering from so many infelicities, I don't know whether I should infect my code with its corrupting poison barb or just rewrite all of the base libraries and the interface to the Haskell runtime from scratch!

Anyways, `readFile` can fail in many ways that are not apparent in its type signature. The file might not even exist, for starters!

### **STOP! Read all about Haskell's extensible exception hierarchy and proper exception handling techniques in the [Control.Exception](https://hackage.haskell.org/package/base-4.9.0.0/docs/Control-Exception.html) module.**

-----

It's time to put your skills to the test! 

## The challenge

First, stand up and pull your pants up as high as they will go. Next, check out the `03` branch and poke around the hip new code!

    $ git checkout 03
    $ tree
    .
    ├── app
    │   └── Main.hs
    ├── package.yaml
    ├── slacky.cabal
    ├── src
    │   ├── Control
    │   │   └── Lens.hs
    │   ├── Slack
    │   │   ├── API
    │   │   │   └── RTM
    │   │   │       └── Start.hs
    │   │   └── Types
    │   │       ├── Channel.hs
    │   │       ├── IM.hs
    │   │       ├── RTM
    │   │       │   └── Start.hs
    │   │       └── User.hs
    │   └── Slacky
    │       └── Prelude.hs
    ├── stack.yaml
    └── test
        ├── Slack
        │   └── Types
        │       ├── ChannelSpec.hs
        │       ├── IMSpec.hs
        │       ├── RTM
        │       │   └── StartSpec.hs
        │       └── UserSpec.hs
        └── Spec.hs

Start with the `Slack.Types.RTM.Start` module, which should lead you to the `Slack.Types.User`, `Slack.Types.Channel`, and `Slack.Types.IM` modules. (Each module contains comments about how to run the relevant tests).

Then, open up `Main` and attempt to piece what we've got together. Good luck! And don't forget about the pants!

## The solution

If you're stuck, contact me via email at my full name (GitHub username) at gmail.com. I'll read and respond to everything.

Then, check out the `03-solution` branch to compare your solution to mine.

-----

[[Onward!|04 Logging and unlifting monads]]