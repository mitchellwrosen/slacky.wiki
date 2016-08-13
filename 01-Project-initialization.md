# Project initialization

**Read** this tutorial if:

- You are unfamiliar with how Haskell packages are defined and built.
- You accidentally dropped your signed copy of _The Art of the Deal_ in the toilet and it's still desiccating out in the sun.

**Skip** this tutorial if:

- You know how to `git clone` and `stack build`.
- You're all out of bubblegum.

-----

Download the [stack](https://docs.haskellstack.org/en/stable/README/) build tool and check out the `01` branch. Run `stack build` to build the empty project.

`stack build` may complain that you need to run `stack setup` first.

    $ git clone git@github.com:mitchellwrosen/slacky.git
    $ cd slacky
    $ git checkout 01
    $ stack build

Let's peek at the files.

```
.
├── app
│   └── Main.hs
├── package.yaml
├── slacky.cabal
└── stack.yaml
```

-----

#### stack.yaml

    resolver: lts-6.11

This is a metadata file that contains information about where to locate our project dependencies. It points at the [lts-6.11 snapshot](https://www.stackage.org/lts-6.11). This means that if we, say, depend on package `aeson`, `stack` will download `aeson-0.11.2.1` for us. If we need some other version, or a package that is not in the snapshot, we'll have to pin its version down manually.

-----

#### package.yaml

    name: slacky
    version: 0.1.0.0

    ghc-options: -Wall

    dependencies:
      - base

    library:
      source-dirs: src

    executables:
      slacky:
        source-dirs: app
        main: Main.hs
        ghc-options: -threaded
        dependencies:
          - slacky

This is our project definition file that defines a _library_ and _executable_ component. 

Both components have all warnings turned on (`ghc-options: -Wall`) and depend on `base` (`dependencies: [base]`), so we've pulled those fields out to the top level.

Our library's modules are located in `src/`, which doesn't exist yet.

Our main application is called `slacky`, located in `app/Main.hs`. It depends on the library component of _this_ project (`dependencies: [slacky]`), and is compiled with the threaded runtime.

-----

#### slacky.cabal

This file is generated from `package.yaml` when you run `stack build`. It is committed to the repo because there is an alternative build tool called `cabal` that needs this file and cannot generate it from `package.yaml`. No touchy.

-----

Now let's run `slacky`!

    $ stack build // if you forgot to before
    $ stack exec slacky
    Hello, world!

We can also set up a file-watcher that will recompile our project when anything changes:

    $ stack build --fast --file-watch

Or, for an even faster solution, check out [ghcid](https://github.com/ndmitchell/ghcid).

[[Onward!|02 Making an HTTP GET]]