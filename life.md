[[source](https://github.com/dfujim/bdata/blob/master/bdata/life.py)]

A dictionary [`mdict`](https://github.com/dfujim/mudpy/wiki/containers.mdict) of probe lifetimes. 

Example:

```python
import bdata as bd
lifetime = bd.life.Li8
error = bd.life.Li8_err
```

Probes implemented are keyed by isotope

| Species | Isotope Key |
|:-- |:-- |
|Actinium | [`Ac230`], [`Ac232`], [`Ac234`]|
|Beryllium| [`Be11`] |
|Fluorine|[`F20`]|
|Lithium|[`Li8`], [`Li9`], [`Li11`]|
|Magnesium|[`Mg29`], [`Mg31`], [`Mg33`]|
|Sodium|[`Na26`]|

[`Ac230`]: https://doi.org/10.1016/j.nds.2012.08.002
[`Ac232`]: https://doi.org/10.1016/j.nds.2006.09.001
[`Ac234`]: https://doi.org/10.1016/j.nds.2007.02.003
[`Be11`]: https://doi.org/10.1016/j.nuclphysa.2012.01.010
[`F20`]: https://doi.org/10.1103/PhysRevC.99.015501
[`Li8`]: https://doi.org/10.1103/PhysRevC.82.027309
[`Li9`]: https://doi.org//10.1103/PhysRevC.13.835
[`Li11`]: https://doi.org/10.1016/j.nuclphysa.2012.01.010
[`Mg29`]: https://doi.org/10.1016/j.nds.2012.04.001
[`Mg31`]: https://doi.org/10.1016/j.nds.2013.03.001
[`Mg33`]: https://doi.org/10.1016/j.nds.2011.04.003
[`Na26`]: https://doi.org/10.1016/j.nds.2016.04.001