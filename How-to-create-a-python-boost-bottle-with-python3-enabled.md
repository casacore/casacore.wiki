# How to create a python-boost bottle with python3 enabled

```
$ brew update
$ brew uninstall boost-python
$ brew install --build-bottle boost-python --with-python3
$ brew bottle boost-python
```

then make a new bintray release and upload bottle to:

https://bintray.com/casacore/homebrew-bottles/boost-python