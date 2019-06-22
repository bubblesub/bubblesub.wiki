# Bubblesub Wishes
This page contains the list of all features that `bubblesub` wishes to have. If you are a developer, please help us implementing them, thank you in advance for your hard work!

If you want to know something more about the following features, feel free to join our IRC Channel: `#bubblesub` on `irc.rizon.net`

## Bubblesub features
- Port `setup.py` to `pyproject.toml` once it's mature enough
  - Split commands into separate scripts
- Implement a `srt` parser, add import and export feature
- Import the `Lua` + `Moonscript` engine used by `Aegisub`
- Add more tests related to API and missing commands

## Bubblesub environment
- Start versioning
- Release binaries on `pypi`, figure out a way to automate it (possibly with `travis`)
- Create `bubblesub`'s plugins that make use of neural network or other techniques with the aim of improving the fansubbing process
- Possibly move `libass.py` to a separate project called `pyass`
- Create a binary release for `pyffms2` and `pyass` using Docker and CI