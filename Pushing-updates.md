Once changes have been made to files in the `bdata` repository, and committed to the master branch, these changes should be pushed out to [PyPI] for distribution. Here is how to do it:

### 1. Update the version number

In the [`bdata/version.py`](https://github.com/dfujim/bdata/blob/master/bdata/version.py) file, change the version number string 

```python
__version__ = '6.7.2'
```

to something reasonable using the [semantic versioning rules](https://semver.org/). Here's a quick breakdown: 

* Major version X (X.y.z | X > 0) 
    * It **MUST** be incremented if any backwards incompatible changes are introduced to the public API. 
    * It MAY also include minor and patch level changes. 
    * Patch and minor versions **MUST** be reset to 0 when major version is incremented.
* Minor version Y (x.Y.z | x > 0) 
    * It **MUST** be incremented if new, backwards compatible functionality is introduced to the public API. 
    * It **MUST** be incremented if any public API functionality is marked as deprecated. 
    * It MAY be incremented if substantial new functionality or improvements are introduced within the private code. 
    * It MAY include patch level changes. 
    * Patch version **MUST** be reset to 0 when minor version is incremented.
* Patch version Z (x.y.Z | x > 0) 
    * It **MUST** be incremented if only backwards compatible bug fixes are introduced. A bug fix is defined as an internal change that fixes incorrect behavior.

### 2. Make a release

This repository is set up with a GitHub Workflow to automatically push changes to the [PyPI] when a new release is made. Old releases can be found [here](https://github.com/dfujim/bdata/releases). By clicking on the title of the last release, you are able to find a link which shows you all the commits since that release. Please mention these changes in the release description. 

* The tag should be the version number which you set in the prior step. 
* The title should be `bdata`

When you are happy with the description click on "Publish release"

### 3. Check the workflow

You will see on [this page](https://github.com/dfujim/bdata/actions) that the workflow will begin to run. It may take a few seconds. If successful then [PyPI] should have the new updates.

[PyPI]: https://pypi.org/project/bdata/