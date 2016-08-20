# Making an HTTP GET

**Read** this tutorial if:

  - You are unfamiliar with the Slack API.
  - You don't know what library to use to perform an HTTP GET.
  - You don't know how to download and install a project dependency.

**Skip** this tutorial if:

  - You figure the Slack API is simple enough (it is).
  - You know how to use `wreq`.

-----

To write a Slack client, we'll need to use the [Slack API](https://api.slack.com/). Leaf through those docs a bit, they are actually quite comprehensive.

I'm no Slack employee, but I could be if I applied and then passed the interview, but I don't really want to; anyways, I'm no Slack employee, but it looks like there are three APIs we could use:

- [Web API](https://api.slack.com/methods) (traditional REST)
- [Real Time Messaging API](https://api.slack.com/rtm) (websockets)
- [Events API](https://api.slack.com/events-api) (inverted Web API)

The Events API requires us to configure our own public Web server for Slack to POST to when there are events of interest. No thanks.

I decided to go with the Real Time Messaging API. According to the docs,

> To begin a RTM session make an authenticated call to the rtm.start API method. This provides an initial set of team metadata and a message server WebSocket URL.

[Read](https://api.slack.com/methods/rtm.start) the documentation for the `rtm.start` method, then check out the `02` branch.

    $ git checkout 02

### STOP! Go read all of the code.

-----

You should have discovered the following:

- I added a dependency on three new packages by adding a `dependencies` field to the `library` component in `package.yaml`
- I added a `default-extensions` field containing `OverloadedStrings` in `package.yaml`
- I created a `Slacky.Prelude` module which will house the common imports that other modules can use.
- I created a `Control.Lens` module that you should stay far, far away from.
- I stubbed out a single method `rtmStart` in the `Slack.API.RTM.Start` module for you to implement, with a helper function called `setParam`.

`OverloadedStrings` is a commonly-enabled extension that makes string literals' type context-sensitive. For our purposes, because we are interacting with a third-party library that uses `Text` values, we enable this extension to simplify creating them.

You can create a Slack API token for testing and development [here](https://api.slack.com/docs/oauth-test-tokens).

You can find the documentation for the `wreq` package [here](https://hackage.haskell.org/package/wreq). Specifically, check out the `Network.Wreq` module.

## The challenge

Implement the `rtmStart` function, which should barf out a big ugly response body containing JSON.

To test your function, hop into a GHCi shell.

    $ stack ghci
    > rtmStart "my-api-token"

You can reload your code with `:r`.

    > :r 
    Ok, modules loaded: Control.Lens, Slack.API.RTM.Start, Slacky.Prelude, Main.

## The solution

If you're stuck, contact me via email at my full name (GitHub username) at gmail.com. I'll read and respond to everything.

Then, check out the `02-solution` branch to compare your solution to mine.

-----

[[Onward!|03 Parsing JSON and catching exceptions]]