[[source]]

The bdata object is a data container with some basic analysis capabilities, designed to read out [MUD] data files and to provide user-friendly access to the file headers and provide asymmetry calculations. It will also attempt to download [MUD] files from the [archive] if it cannot find them on your local machine. 

Inherits from [`mdata`]. 

## Object Map

**Signature**: 

`bdata(run_number=None, year=None, filename='')`

Examples:
    
```python
b = bdata(40001)                      # read run 40001 from the current year. 
b = bdata(40001, year=2017)           # read run 40001 from year 2017.
b = bdata(filename='filename.msr')    # read file from local file
```        

**Functions**: 

| Signature | Description |
| -------- | -------- |
| [`asym(option="", omit="", rebin=1, hist_select='', nbm=False, deadtime=0, scan_repair_options='')`](https://github.com/dfujim/bdata/blob/303fd8022b25ede527dacba627208f7e718c75d5/bdata/bdata.py#L1875-L2093) | Calculate asymmetry. |
| [`get_deadtime(self, dt=1e-9, c=1, return_minuit=False, fixed='c')`](https://github.com/dfujim/bdata/blob/3197c29ab5a9a0290fa0ecee50cd5fe0c8ae538e/bdata/bdata.py#L1655-L1673) | Get deadtime estimate in s, scaling factor, or chi2 |
| [`get_time(n=0, rebin=1)`](https://github.com/dfujim/bdata/blob/303fd8022b25ede527dacba627208f7e718c75d5/bdata/bdata.py#L2513-L2519) | Get time axis for mode 2 runs |

## Other Properties

Some additional calculated properties not found in the raw MUD files: 

- `beam_keV`: implantation energy in keV
- `beam_keV_err`: implantation energy error in keV
- `pulse_s`: Beam on pulse duration in seconds

## Special Rules For Attributes

   If an attribute is not found in bdata, it will look for the 
   attribute in the mdict objects in the order: 
1. camp
2. epics
3. ppg
4. hist.

Note that this second-level attribute search is slower than regular access.

[archive]: https://cmms.triumf.ca/mud/runSel.html
[source]: https://github.com/dfujim/bdata/blob/master/bdata/bdata.py
[MUD]: https://cmms.triumf.ca/mud/
[`mdata`]: https://github.com/dfujim/mudpy/wiki/mdata

## Adding missing information

The dictionaries `ppg`, `camp`, and `hist` all have a `set(key, **kwargs)` function for adding new information to the bdata object. 

Example: 

```python
data.ppg.set('dwelltime', mean=10)
```

the set value is then 

```
 description: ''
        high: nan
   id_number: -1
         low: nan
        mean: 10
        skew: nan
         std: nan
       title: ''
       units: ''
```