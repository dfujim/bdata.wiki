[[source](https://github.com/dfujim/bdata/blob/master/bdata/bmerged.py)]

Object for combining [bdata] objects. Unlike [bjoined], `bmerged` should look and behave more or less identically to the [bdata] object. In this way, runs can be combined and replaced in existing code with little modification. Histograms are combined in the same was as [bjoined]: counts are summed over to emulate data taken within a single run. [bdata] asymmetry calculations operate on these summed histograms. 

## Object Map

**Signature**: 

`bmerged(bdata_list)`

Examples:
    
```python
blist = [bdata(r, year=2019) for r in range(40010, 40013)] # read runs 40010-40012
bjnd = bmerged(blist)                                      # combine these runs
```

[bdata]: https://github.com/dfujim/bdata/wiki/bdata
[bjoined]: https://github.com/dfujim/bdata/wiki/bjoined