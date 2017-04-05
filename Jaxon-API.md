# Presets
Handler for `presets` array

#### get ( ) 
Usage: Get a copy of the `presets`  
Returns `array`: A copy of `presets`  

#### reset ( )  
Usage: Reset `presets` to `standardPresets` given to Jaxon  
Returns `undefined`: Nothing

#### load ( /*array*/ presets )  
Usage: Loads the given `presets` into `presets`  
Returns `object`: Copy of `presets`

#### add ( /*Object*/ Preset, /*integer*/ positionIndex )  
Usage: Saves `Preset` into `presets`  
Optionally you can define it's position in the `presets` array.  
Negative numbers are calculated from the back  
Returns `array`: Copy of `presets`

#### remove ( /*integer*/ positionIndex )  
Usage: Removed `Preset` with index from `presets`  
Optionally you can define it's position in the `presets` array.  
Negative numbers are calculated from the back  
Returns `array`: Copy of `presets`

#### removeWhere ( /*string*/ key, /*Anything*/ val )  
Usage: Remove any `Preset` that contains `key` - `val` match  
Returns `boolean`: Success

#### saveToDisk ( )  
Usage: Saves `presets` to userData folder on disk    
Returns `boolean`: Success  

#### loadFromDisk ( )  
Usage: Loads `presets` from userData folder into `presets`    
Returns `boolean`: Success  


# Preset
A data controller for each `Preset`.

#### get ( )  
Usage: Get `this_Preset`  
Returns `object`: A copy of the `this_Preset`

#### updateTo ( /*object*/ Preset )  
Usage: Loads the given `Preset` into `this_Preset`  
Returns `object`: Copy of `this_Preset`

#### getProp ( /*string*/ propName )  
Usage: Get a property from `this_Preset`  
Returns `var`: The value of requested property of `this_Preset` or `undefined`. 

#### setProp ( /*string*/ propName, /*anything*/ value )  
Usage: Set property of `Preset` with `propName` to `value`  
Returns `var`: A copy of the set property value or `undefined`


# UiPreset
Extends `Preset`  
A special preset that is not part of `presets` for the user interface to manipulate  

#### reset ( )  
Usage: Reset `UiPreset` to `standardPreset`  
Returns `object`: `this_Preset`

