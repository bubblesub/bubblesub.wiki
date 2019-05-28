- research crash in video worker, apparent in tests
- research regex depreciation warnings
- research penchant alternatives (https://github.com/barrust/pyspellchecker ?)
- add ci badge
- port setup.py to pyproject.toml, split commands into separate binaries
- start versioning
- release binaries on pypi, figure out a way to automate it (possibly with travis?)
- kill scipy dependency (it's used ONLY to write WAV files, which we can do perfectly fine by ourselves)

- consider moving libass.py to a separate project, pyass, and consider making pyffms2 and pyass their own binary releases with their own cross compilation docker builds and ci setups