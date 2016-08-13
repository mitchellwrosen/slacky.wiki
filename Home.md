Welcome to the unimaginatively-named `slacky` tutorial! `slacky` is an unobtrusive [slack](https://slack.com/)  chat client in the shell. _In_ the shell, I say!

Here is a sample session:

    $ ls
    app LICENSE package.yaml README.md slacky.cabal src stack.yaml
    [general] mitchellsalad: u going to the party later
    [general] mitchellsalad: at girls house
    [general] mitchellsalad: ?
    [general] mitchellsalad: is girl
    $

You see, all I did was _something_ at the shell, and below the command's output appeared all slack messages I received since last poll. Magic! All credit for this idea goes to [David Thomas](https://github.com/dlthomas) - you can see his proof-of-concept work in the [genies](https://github.com/dlthomas/genies) repo.

This is an interactive tutorial aimed at beginner to intermediate Haskellers. However, you should already be comfortable with:

- UNIX fundamentals
- Monadic IO

Each lesson will mostly involve you implementing the app from the ground up by checking out a branch, implementing the missing functions, and running the accompanying test suite (if any).

No peeking at master!

[[Onward|01 - Project initialization]]
