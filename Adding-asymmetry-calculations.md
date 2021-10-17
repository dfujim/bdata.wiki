Edits are expected to take place in the [`bdata`](https://github.com/dfujim/bdata/blob/master/bdata/bdata.py) object. 

### Add alternate options for recognizing command

Presumably if you're adding the new asymmetry command `awesome_asym_calculation`, you don't want to have to type that out each time. Users will more likely want to shorten it to something like `awe` or `aac` or something. The [`option`] dictionary in the [`bdata`] object definition is to make these alternate definitions and link them to your new command name. 

```python
    # options for asymmetry calculation
    option = {  ''                      :'',
                
                'adif'                  :'alpha_diffusion',
                'ad'                    :'alpha_diffusion',
                'adiff'                 :'alpha_diffusion',
                
                'atag'                  :'alpha_tagged',
                'at'                    :'alpha_tagged',

                # add yours here, preferably in alphabetical order
                'aac'                   :'awesome_asym_calculation',
                'awe'                   :'awesome_asym_calculation',
                
                # etc ...
             }
```

### Add private functions to help with the calculation

* Some helper functions exist already, these are all prefixed with a single underscore. 
* Please keep function definitions in alphabetical order. 
* If your new calculation type uses an equation of the format `(F-B) / (F+B)`, then use the [`_get_asym_simple`] function to do this. Or, if its a TI run mode, use [`_correct_baseline_simple`] to ensure that baseline corrections are implemented. See some of the other helper functions as examples. 

### Add your calculation type to [`asym`]

The function [`asym`] is the main asymmetry calculator, so you'll need to add your option to it. Note that TI and TD run modes are separated so you'll have to add it to each type. 

The return value of [`asym`] should be a tuple of the format `(x, y, y_error)` in most cases. Please try to keep this consistent. Otherwise, the return value should be a [`mdict`] object with the format `key: (y, y_error)`. 

### Add to the documentation

Your new option needs to be documented so people know how to use it. The first place is in the docstring of the [`asym`] function in the [`bdata`] object. The second place is in [this wiki entry](https://github.com/dfujim/bdata/wiki/bdata.asym#input-description).

[`option`]: https://github.com/dfujim/bdata/blob/9f8a7f586c403031f71d50fcfa53af75e276a64c/bdata/bdata.py#L444
[`_get_asym_simple`]: https://github.com/dfujim/bdata/blob/9f8a7f586c403031f71d50fcfa53af75e276a64c/bdata/bdata.py#L1377
[`_correct_baseline_simple`]: https://github.com/dfujim/bdata/blob/9f8a7f586c403031f71d50fcfa53af75e276a64c/bdata/bdata.py#L934
[`asym`]: https://github.com/dfujim/bdata/blob/9f8a7f586c403031f71d50fcfa53af75e276a64c/bdata/bdata.py#L1879
[`bdata`]: https://github.com/dfujim/bdata/blob/master/bdata/bdata.py
[`mdict`]: https://github.com/dfujim/mudpy/wiki/containers.mdict