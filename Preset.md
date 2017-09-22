# Preset
A data controller for each `Preset`.

### get ( )  
Usage: Get `this_Preset`  
Returns `object`: A copy of the `this_Preset`

### load ( )  
Usage: Loads the given `Preset` into `this_Preset`  
Returns `object`: Copy of `this_Preset`

### getProp ( /*string*/ propName )  
Usage: Get a property from `this_Preset`  
Returns `var`: The value of requested property of `this_Preset` or `undefined`. 

### setProp ( /*string*/ propName, /*anything*/ value )  
Usage: Set property of `Preset` with `propName` to `value`  
Returns `var`: A copy of the set property value or `undefined`

### reset ( )  
Usage: Rebuild this `Widget` any unsaved SUI data will be lost.  
Returns `object`: `Success`
