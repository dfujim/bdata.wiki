These instructions are for assigning new variables in the MUD file a common key. The main object to edit is to modify the appropriate [`dkeys`] dictionary (either [`dkeys_camp`], [`dkeys_ppg`], or [`dkeys_epics`])in the [`bdata`](https://github.com/dfujim/bdata/blob/master/bdata/bdata.py) object. Simply add key as 

```python
"variable title" : "new_key",
```

to the dictionary. 

Tips: 

* Try to avoid starting variables with numbers, using math operators (`+`, `-`, etc), or using spaces so that people can use the dot operator to quickly access variables.
* Be careful choosing a new name for the variable. Ideally this should never change to maintain backwards compatibility. 

Note that unknown keys are simply added to the expected dictionary based on their titles. 

[`dkeys`]: https://github.com/dfujim/bdata/blob/aaa2f54f4152ee313e4a55d47a3982d441fe3f27/bdata/bdata.py#L403
[`dkeys_camp`]: https://github.com/dfujim/bdata/blob/aaa2f54f4152ee313e4a55d47a3982d441fe3f27/bdata/bdata.py#L245
[`dkeys_ppg`]: https://github.com/dfujim/bdata/blob/aaa2f54f4152ee313e4a55d47a3982d441fe3f27/bdata/bdata.py#L131
[`dkeys_epics`]: https://github.com/dfujim/bdata/blob/aaa2f54f4152ee313e4a55d47a3982d441fe3f27/bdata/bdata.py#L335