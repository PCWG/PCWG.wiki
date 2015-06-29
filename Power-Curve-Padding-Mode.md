# Power Curve Padding Mode

The power curve padding mode describes how to extrapolate measurement to bins that have not reached the [Power Curve Minimum Count](https://github.com/peterdougstuart/PCWG/wiki/Power-Curve-Minimum-Count).

There are 4 Options:
* Linear
* Observed
* Specified 
* Max

### Linear
A linear interpolation will be performed between the last observed data point and the given rated power at cut-out wind speed.
### Observed
The missing bins will be assumed to be identical as the last observed bin, up to cut-out wind speed.
### Specified 
The missing bins will be assumed to be identical to the [specified power curve](https://github.com/peterdougstuart/PCWG/wiki/Specified-Power-Curve), up to cut-out wind speed.
### Max
The missing bins will be assumed to be identical as the bin with the largest mean power value, up to cut-out wind speed.



## See Also:
* [Power Curve Minimum Count](https://github.com/peterdougstuart/PCWG/wiki/Power-Curve-Minimum-Count)