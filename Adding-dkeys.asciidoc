These instructions are for assigning new variables in the MUD file a common key. The main object to edit is to modify the `dkeys` dictionary in the [`bdata` object](https://github.com/dfujim/bdata/blob/master/bdata/bdata.py). Simply add key as 

```python
"variable title" : "new_key",
```

to the dictionary. 

Tips: 

* Try to avoid starting variables with numbers, using math operators (`+`, `-`, etc), or using spaces so that people can use the dot operator to quickly access variables.
* Be careful choosing a new name for the variable. Ideally this should never change to maintain backwards compatibility. 

Note that unknown keys are simply added to the expected dictionary based on their titles. 