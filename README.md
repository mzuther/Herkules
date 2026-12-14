![PyPI - Version](https://img.shields.io/pypi/v/herkules)
![PyPI - License](https://img.shields.io/pypi/l/herkules)

# Herkules

_Crawl directories with style_

<figure style="display: flex; flex-flow: column; max-width: 25em;">
  <img src="include/hercules_beetle_george_shaw.jpg"
       alt="Illustration of a Hercules beetle" />
  <figurecaption>
    <small>
      <em>
        Illustration by George Shaw (obtained from
        <a href="https://en.wikipedia.org/wiki/File:%22_Hercules_beetle_illustration_from_The_Naturalist%27s_Miscellany_(1789-1813)_by_George_Shaw_(1751-1813)._%22.jpg">
          Wikimedia Commons</a>)
      </em>
    </small>
  </figurecaption>
</figure>

## Introduction

Herkules is named after the beautiful large Hercules beetle (Dynastes hercules).
It provides a recursive, filtered and sorted list of the contents of a given
root directory. I find it easier to use than Python's `os.scandir`, but your
mileage may differ.

## Installation

StempelWerk is currently developed in **Python 3.12**. The tests also run
successfully on _Python 3.11_ and _Python 3.15_:

```bash
# bash
./scripts/test_with_python "cpython3.11"
./scripts/test_with_python "cpython3.15"
```

That being said, I strongly recommend using the latest version available
(from your Linux distribution or [python.org](https://www.python.org/).
Otherwise, you risk severe damage from recent security issues.

Unless you want to test Herkules, simply import it after installing from PyPI.
For a very simple "no-options" experience, you can also execute the included
script:

```bash
# bash
pip install herkules
herkules "./directory/"
```

For testing, you must install Herkules into a virtual environment. The
easiest way is to run:

```bash
# bash
./scripts/bootstrap
```
or

```ps1
# PowerShell
.\scripts\bootstrap.ps1
```

## Execution

See [example_herkules.py](./example_herkules.py) for example code and an
explanation of the parameters.

## Code of conduct

Please read the [code of
conduct](https://github.com/mzuther/Herkules/blob/main/CODE_OF_CONDUCT.md)
before asking for help, filing bug reports or contributing to this project.
Thanks!

## Licensing and copyright

Copyright (c) 2022-2026 [Martin Zuther](https://www.mzuther.de/)

This program is free software and licensed under the terms of the [BSD 3-Clause
License](https://github.com/mzuther/Herkules/blob/main/LICENSE.md).

**Thank you for using free software!**

### Use of AI

If it matters to you, none of my code for this project was written by LLMs.
Therefore, you can use Herkules without wondering about the ethical use
of AI-generated content (such as copyright issues).
