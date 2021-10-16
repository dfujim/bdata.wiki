Edits are expected to take place in the [`bdata`](https://github.com/dfujim/bdata/blob/master/bdata/bdata.py) object. 

## Setup Tasks

### Add alternate options for recognizing command

Presumably if you're adding the new asymmetry command `awesome_asym_calculation`, you don't want to have to type that out each time. Users will more likely want to shorten it to something like `awe` or `aac` or something. The `option` dictionary in the `bdata` object definition is to make these alternate definitions and link them to your new command name. 

```python
    # options for asymmetry calculation
    option = {  ''                      :'',
                
                'adif'                  :'alpha_diffusion',
                'ad'                    :'alpha_diffusion',
                'adiff'                 :'alpha_diffusion',
                
                'atag'                  :'alpha_tagged',
                'at'                    :'alpha_tagged',

                # add yours here, preferably in alphabetical order
                'awe'                   :'awesome_asym_calculation',
                'aac'                   :'awesome_asym_calculation',

                # etc ...
             }
```