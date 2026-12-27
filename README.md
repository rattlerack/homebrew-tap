# rattlerack/homebrew-tap

The Homebrew formula of [rack](https://rattlerack.com), the package manager and build tool for the Rattle language.

```sh
brew install rattlerack/tap/rack
```

It needs a Mac with Apple silicon and macOS 27 or later. Then make a program, with the Rattle toolchain that rack installs for it:

```sh
rack init hello --kind bin
cd hello
rack lock
rack run
```

[Your first Rattle program](https://rattlerack.com/docs/tutorials/first-program) goes on from there. To update rack, run `brew upgrade rack`; to remove
it, `rack self uninstall`, which takes away its toolchains and cache, and then `brew uninstall rack`.

Each release of rack writes the formula anew. To report a problem, open an issue at [rattlerack/rack](https://github.com/rattlerack/rack/issues).

Rattle is an experimental research language and toolchain. RattleRack gives no production guarantee, and is not affiliated with Rattle's authors.
