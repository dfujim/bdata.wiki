Welcome to the bdata wiki! This documentation covers the usage and functionality the package and the objects it defines.  

* [Installation and first startup](https://github.com/dfujim/bfit/wiki/Installation-and-first-startup) (notes from [bfit])
* [Asymmetry calculation details](https://github.com/dfujim/bfit/wiki/Asymmetry-calculation) ([bfit] wiki)
* [Developer notes](https://github.com/dfujim/bdata/wiki/Developer-notes)

### Objects References
* [`bdata`] [object]: access β-NMR and β-NQR [MUD] files
* [`bjoined`](bjoined) [object]: append [`bdata`] objects
* [`bmerged`](bmerged) [object]: combine [`bdata`] objects
* [`life`](life) [[`mdict`] object]: dictionary of probe lifetimes. 
* [`containers`](https://github.com/dfujim/bdata/wiki/containers) [module]: specially defined [`mdict`] objects with set function. 
* [`exceptions`](https://github.com/dfujim/bdata/wiki/exceptions) [module]: custom exceptions and warnings for common issues 
* [`asym_fns`](https://github.com/dfujim/bdata/wiki/asymmetry_functions) [module]: functions for calculating asymmetries and errors

[bfit]: https://github.com/dfujim/bfit
[MUD]: https://cmms.triumf.ca/mud/
[`mdict`]: https://github.com/dfujim/mudpy/wiki/containers.mdict
[`bdata`]: bdata