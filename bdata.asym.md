This function controls how the asymmetry is calculated. [[source](https://github.com/dfujim/bdata/blob/303fd8022b25ede527dacba627208f7e718c75d5/bdata/bdata.py#L1875-L2093)]

## Function signature

```python
asym(option="", omit="", rebin=1, hist_select='', nbm=False, deadtime=0, scan_repair_options='', slr_bkgd_corr=True, slr_rm_prebeam=True)
```

## Usage description

| Input | Type | Description |
|:-- |:-- |:-- |
| [`option`] | string | Controls what kind of asymmetry is calculation. |
| [`omit`] | string | Mode 1 bins to omit if space separated string in options is not feasible. |
| [`rebin`] | int | Weighted average over this many bins to reduce array length by a factor of rebin. |
| [`hist_select`] | string | string to specify which histograms get combined into making the asymmetry calculation. Deliminate with `,`, `;`, or ` `. |
| `nbm` | boolean | If True, use neutral beam monitors in calculations. |
| `deadtime` | float | Detector deadtime used to correct counter values (s) |
| [`scan_repair_options`] | string | Dictates treatment options for scans. Deliminate options with `:`. |
| `slr_bkgd_corr` | bool | If true, apply background correction. SLR only. |
| `slr_rm_prebeam` | bool | If true, return arrays with prebeam bins removed. SLR only. |

## Asymmetry calculation details

For the B-NMR spectrometer with detector histograms `F` (forward), and `B` (backward). The `+` and `-` signs indicate the sense of the polarization as determined by the laser helicity.

| Calculation Type | Equation | 
| :-- | :-- |
| Single helicity | `(F-B)/(F+B)` |
| Combined helicity | `(r-1)/(r+1)` where `r = sqrt( [(B+)(F-)] / [(F+)(B-)] )`|
| Single counter | `(+ - -)/(+ + -)` for each F, B |
| Alpha diffusion (NQR only) | `sum(AL0)/sum(L+R)`|
| Alpha tagged (NQR only)| same as single helicity calculations but using only the tagged counters |
| `2e` raw | calculated as in the single helicity method, for each frequency and time bin |
| `2e` differences | Let `0` be the index of the center-most scan in time. Differences asymmetries are then calculated via `raw[i+1]-raw[i-1]`, where `raw` is as calculated in the above line. |
| `2e` slopes | Take a weighted least squares fit to the two bins prior and the two bins after the center bin (in time). For each find the value of the asymmetry at the center time position. Take the difference: `post-prior`. |

For the B-NQR spectrometer we make the substitutions of `F = R` and `B = L` in the above calculations for the right and left detectors respectively. 

## Data corrections

### Mode 1 (TI)

- Manual removal of unwanted bins. 
- Provides the option of deadtime correction. Set to zero to disable.
- Baseline correction
    - Fit the baseline on a scan-by-scan basis with a linear line and subtract from the data to flatten. The mean of the subtracted linear function is added back to keep the average the same. 
    - Requires removal of incomplete scans
- Remove incomplete scans. 
- Scan Combination:
     - The run may be considered to be a single scan with long integration time. To this effect, the histogram bins are summed according to their frequency bin, and the errors are considered to be Poissonian.
     - Otherwise, we take the mean of the non-zero counts in each bin, with errors treated still as Possionian.
           
### Mode 2 (TD)
                
- Automatically removes prebeam bins. 
- Corrects for a time-independent background. Subtract mean prebeam counts from each detector. 
- Provides the option of deadtime correction. Set to zero to disable.
- Rebinning: 
    - returned time is average time over rebin range
    - returned asymmetry is weighted mean
               
### `2e` Mode

- Prebeam bin removal. 
- Postbeam bin removal. Assumes beamoff time is 0. 
- Splits saved 1D histograms into 2D.
- Deadtime corrections are not yet available for this mode. 

## Input Description

### option

A string indicating what kind of output one desires. 

**Mode 1 options**

All options can include a space deliminated list of bins or ranges of bins which will be omitted. ex: "raw 1 2 5-20 3".

| Input string | Input shorthand | Output description |
| :-- | :-- | :-- |
| `""` | `""` | dictionary of 2D numpy arrays keyed by `{"p", "n", "c", "freq"}` corresponding to the outputs of the `p`, `n`, and `c` options described in this table. Each dictionary entry is a tuple of the form `(val, err)`, other than `freq` which is an `np.ndarray` of the centers of the frequency bins. Default return state for unrecognized options. |
| `raw` | `r` | same output as the `h` option described in this table. Results are not combined by frequency. |
| `raw_split_scan` | `rs` | same output as the `r` option described in this table, but the dictionary values point to lists corresponding to each individual scan. |
| `helicity`| `h` | dictionary 2D numpy arrays keyed by `{"p", "n", "freq"}` corresponding to the outputs of the `p` and `n` options described in this table. Each dictionary entry is a tuple of the form `(val, err)`, other than `freq` which is an `np.ndarray` of the centers of the frequency bins. | 
| `positive` | `p` | 2D `np.ndarray` of `+` helicity state `[freq, val, err]`. |
| `negative` | `n` | 2D `np.ndarray` of `-` helicity state `[freq, val, err]`. |
| `forward` | `f` | 2D `np.ndarray` of forward counter `[freq, val, err]`. |
| `backward` | `b` | 2D `np.ndarray` of backward counter `[freq, val, err]`. |
| `left` | `l` | 2D `np.ndarray` of left counter `[freq, val, err]`. |
| `right` | `r` | 2D `np.ndarray` of right counter `[freq, val, err]`. |
| `combined` | `c` | 2D `np.ndarray` of 4-counter combined asymmetry `[freq, val, err]`. |

**Mode 2 options**

| Input string | Input shorthand | Output description |
| :-- | :-- | :-- |
| `""` | `""` | dictionary of 2D numpy arrays keyed by `{"p", "n", "c", "time_s"}` corresponding to the outputs of the `p`, `n`, and `c` options described in this table. Each dictionary entry is a tuple of the form `(val, err)`, other than `time_s` which is an `np.ndarray` of the center of the time bins. Default return state for unrecognized options. |
| `helicity`| `h` | dictionary 2D numpy arrays keyed by `{"p", "n", "time_s"}` corresponding to the outputs of the `p` and `n` options described in this table. Each dictionary entry is a tuple of the form `(val, err)`, other than `time_s` which is an `np.ndarray` of the center of the time bins. | 
| `positive` | `p` | 2D `np.ndarray` of `+` helicity state `[time_s, val, err]`. |
| `negative` | `n` | 2D `np.ndarray` of `-` helicity state `[time_s, val, err]`. |
| `forward` | `f` | 2D `np.ndarray` of forward counter `[time_s, val, err]`. |
| `backward` | `b` | 2D `np.ndarray` of backward counter `[time_s, val, err]`. |
| `left` | `l` | 2D `np.ndarray` of left counter `[time_s, val, err]`. |
| `right` | `r` | 2D `np.ndarray` of right counter `[time_s, val, err]`. |
| `combined` | `c` | 2D `np.ndarray` of 4-counter combined asymmetry `[time_s, val, err]`. |
| `alpha_diffusion` | `ad` | 2D `np.ndarray` of alpha diffusion ratio `[time_s, val, err]`. Only in `2h` mode. |
| `alpha_tagged` | `at` | dictionary of alpha tagged asymmetries. Each entry has the format of `[val, err]`. Keys: `time_s` (1D `np.ndarray` of times in seconds), `p_wiA`, `n_wiA`, `c_wiA` (coincident with alpha), `p_noA`, `n_noA`, `c_noA` (coincident with no alpha), `p_noT`, `n_noT`, `c_noT` (untagged). Only in `2h` mode. |
            
**Mode `2e` options**

| Input string | Input shorthand | Output description |
| :-- | :-- | :-- |
| `slope_combined` | `sc` | get slope combined helicity states as tuple `(freq, val, err)` |
| `difference_combined` | `dc` | get difference combined helicity states as tuple `(freq, val, err)` |
| `raw_combined` | `rc` | get uncombined helicity states as tuple `(freq, time, val, err)` |

If no options, returns a dictionary with the keys: 

| Key | Value |
| :-- | :-- |
| `dif_p` | `[val, err][frequency]` of pos. helicity asymmetry. |
| `dif_n` | `[ve][f]` of negative helicity asymmetry. |
| `dif_c` | `[ve][f]` of combined helicity asymmetry. |
| `raw_p` | `[ve][f][time]` raw asymmetries of each time bin. Pos hel. |
| `raw_n` | `[ve][f][t]` negative helicity. |
| `raw_c` | `[ve][f][t]` combined helicity. |
| `freq`  | `[f]` frequency values. |
| `time`  | `[t]` time bin values. |
| `sl_p`  | `[ve][f]` pos. hel. of asymmetry calcuated through slopes of pre and post middle time bin. Slope method only for >= 5 time bins, corresponds to >= 3 RF on delays. |
| `sl_n`  | `[ve][f]` negative helicity. |
| `sl_c`  | `[ve][f]` combined helicity. |

### omit

String input denoting which bins (array index) to omit from the asymmetry calculation. One can input single bins (ex: `10`) or ranges of bins which will also exclude both end points inclusively (ex: `10-20`).

Examples: 

- `1 2 3 30-50`
- `1, 4, 55-134` 

### rebin

Integer input `N`. Average the asymmetry in groups of `N` bins. 

### hist_select

If we wished to do a simple asymmetry calculation in the form of 

```                                    
(F-B)/(F+B)
```
            
for each helicity, then we would set

```python
hist_select = 'F+, F-, B+, B-'
```

The pattern is 

1. `counter 1, helicity 1`
2. `counter 1, helicity 2`
3. `counter 2, helicity 1`
4. `counter 2, helicity 2`
            
For alpha diffusion calculations append the two alpha counters
 
```python           
hist_select = 'R+, R-, L+, L-, A+, A-
```            

For alpha tagged calculations do the following

```python            
hist_select = 'R+, R-, L+, L-, TR+, TR-, TL+, TL-, nTR+, nTR-, nTL+, nTL-'
```

where 

- `TR` is the right counter tagged (coincident) with alphas, 
- `TL` is the left  counter tagged with alphas, 
- `nTR` is the right counter tagged with !alphas (absence of), 
- `nLR` is the right counter tagged with !alphas, 

### scan_repair_options

Value should be a `:`-deliminated string composed of the following options, of which all are optional. Ex: `10:omit:overcorrect`

| Input Value | Description |
| :-- | :-- |
| An int | Use this many bins on either end of each scan to estimate the baseline slope on a scan-by-scan basis. Apply baseline slope correction. Default: don't correct the baseline |
| `omit` | Add this keyword to exclude the last scan in the series, if it is incomplete. Default: include all scans |
| `overcorrect` | Add this keyword to include an over-correction factor to the baseline slopes in order to ensure that the final scan-combined asymmetry has a flat baseline. Default: flatten on a scan-by-scan basis. Requires and integer option to estimate the baseline slope from. |
| `scan_sum` or `scan_mean` | Dictate how scans are combined. Functions are applied to the raw counts, not the asymmetry. Default: `scan_sum` |

[`option`]: https://github.com/dfujim/bdata/wiki/bdata.asym#option
[`omit`]: https://github.com/dfujim/bdata/wiki/bdata.asym#omit
[`rebin`]: https://github.com/dfujim/bdata/wiki/bdata.asym#rebin
[`hist_select`]: https://github.com/dfujim/bdata/wiki/bdata.asym#hist_select
[`scan_repair_options`]: https://github.com/dfujim/bdata/wiki/bdata.asym#scan_repair_options