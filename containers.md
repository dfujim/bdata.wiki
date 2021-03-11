[[source](https://github.com/dfujim/bdata/blob/master/bdata/containers.py)]

Defines two new classes `vdict` and `hdict` with the function `set` which allows one to set new entries easily, inheriting from [`mdict`](https://github.com/dfujim/mudpy/wiki/containers.mdict). 

```python
def set(key, **kwargs)
```

where `kwargs` are the slots in the object. 


### Example

```python
import bdata as bd
import matplotlib.pyplot as plt

plt.ion()
d = bd.bdata(40236, 2003)
dat.ppg.set('dwelltime', mean=10)
dat.ppg.set('prebeam', mean=10)
plt.errorbar(*dat.asym('c'))
```