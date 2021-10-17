Edits will take place solely in the [`bdata`](https://github.com/dfujim/bdata/blob/master/bdata/bdata.py) object. 

## Tasks when adding a TI run mode 

### Add unit key

Add the run mode string and unit string to the [`mode1_dict`]

```python
# output keys for mode TI runs
mode1_dict = {  '1f': 'freq',
                '1x': 'freq',
                '1w': 'xpar',
                # ...
             }
```

### Add to [`_get_xhist`]

In the [`_get_xhist`] function, add an option for your new run mode. The option should be the key to accessing your data in the `bdata.hist` dictionary

```python
    def _get_xhist(self):
        """Get histogram data for x axis."""
        
        # histogram name
        if self.mode == '1f':
            xlabel = 'Frequency'
        elif self.mode == '1x':
            xlabel = 'Frequency'
        # etc ... add your new run mode to this list

        # get data
        return self.hist[xlabel].data
```

## Tasks when adding a TD run mode 

### Add run mode to slr switching

In the [`asym`] function, there is an if statement to which you need to add your run mode to:

```python
# SLR -----------------------------------------------------------------
if self.mode in ("20", '2h', "00"):
```

[`mode1_dict`]: https://github.com/dfujim/bdata/blob/9f8a7f586c403031f71d50fcfa53af75e276a64c/bdata/bdata.py#L510
[`asym`]: https://github.com/dfujim/bdata/blob/9f8a7f586c403031f71d50fcfa53af75e276a64c/bdata/bdata.py#L1879
[`_get_xhist`]: https://github.com/dfujim/bdata/blob/9f8a7f586c403031f71d50fcfa53af75e276a64c/bdata/bdata.py#L1659