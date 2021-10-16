Once changes have been made to files in the `bdata` repository, and committed to the master branch, these changes should be pushed out to [PyPI](https://pypi.org/project/bdata/) for distribution. Here is how to do it:

### Update the version number

In the [`bdata/version.py`](https://github.com/dfujim/bdata/blob/master/bdata/version.py) file, change the version number string 

```python
__version__ = '6.7.2'
```

to something reasonable using the [semantic versioning rules](https://semver.org/). Here's a quick breakdown: 

* Major version X (X.y.z | X > 0) **MUST** be incremented if any backwards incompatible changes are introduced to the public API. It MAY also include minor and patch level changes. Patch and minor versions MUST be reset to 0 when major version is incremented.