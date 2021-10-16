Edits are largely expected to take place in the [`bdata`](https://github.com/dfujim/bdata/blob/master/bdata/bdata.py) object. 

## Tasks when adding a TI run mode 

### Add unit key

Add the run mode string and unit string to the `mode1_dict`

```python
# output keys for mode TI runs
mode1_dict = {  '1f': 'freq',
                '1x': 'freq',
                '1w': 'xpar',
                # ...
             }
```

### Add to `_get_xhist`

In the `_get_xhist` function, add an option for your new run mode. The option should be the key to accessing your data in the `hist` dictionary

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

In the `asym` function, there is an if statement to which you need to add your run mode to:

```python
# SLR -----------------------------------------------------------------
if self.mode in ("20", '2h', "00"):
```

