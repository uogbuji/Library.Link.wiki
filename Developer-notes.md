# Library.Link developer notes

## Preparation

You need Github & PyPI update access.

You should also have pypandoc installed, if possible. On Debian-ish systems:

    sudo apt-get install pandoc
    #pandoc is Python 2.x only, so switch to a py2 VM, then:
    pip install pypandoc

Actually at present, until pandoc supports Python 3 we have to generate an RST README by hand and then paste it into setup.py, as discussed below.

## Release

    #Update README.md
    vi README.md

    #Upload to PyPI
    python setup.py sdist #Then check the contents of dist folder
    twine upload dist/*

[Create release online](https://github.com/uogbuji/Library.Link/releases)

Bump version for next release

    vi lib/version.py
    git commit -am "Bump version"
    git push
