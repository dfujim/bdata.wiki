Edits are largely expected to take place in the [`bdata`](https://github.com/dfujim/bdata/blob/master/bdata/bdata.py) object. 

## Add unit key

If a time-integrated run (TI, mode 1) add the run mode string and unit string to the `mode1_dict`:

```python
# output keys for mode TI runs
mode1_dict = {  '1f': 'freq',
                '1x': 'freq',
                '1w': 'xpar',
                # ...
             }
```