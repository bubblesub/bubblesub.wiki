# Bubblesub Wishes
This page contains the list of all features that `bubblesub` wishes to have. If you are a developer, please help us implementing them, thank you in advance for your hard work!

If you want to know something more about the following features, feel free to join our IRC Channel: `#bubblesub` on `irc.rizon.net`

## Bubblesub features
- Kill `scipy` dependency (it's used ONLY to write WAV files, which we would like to implement them internally)
- Research `pyenchant` alternatives (https://github.com/barrust/pyspellchecker could be a valid alternative)
- Port `setup.py` to `pyproject.toml` and split commands into separate binaries
- Implement a `srt` parser
- Import the `Lua` + `Moonscript` engine used by `Aegisub`
- Add more tests related to API and missing commands

## Bubblesub on Windows
- Fix Windows ui problems

## Bubblesub environment
- Start versioning
- Release binaries on `pypi`, figure out a way to automate it (possibly with `travis`)
- Create `bubblesub`'s plugins that make use of neural network or other techniques with the aim of improving the fansubbing process
- Move `libass.py` to a separate project called `pyass`
- Create a binary release for `pyffms2` and `pyass` using Docker and CI