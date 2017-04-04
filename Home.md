# Jaxon API

## UiPreset
Handler for single `Preset` for manipulation.

#### reset ( )  
Usage: Reset `UiPreset` to standard `Template` given to Jaxon  
Returns `undefined`: Nothing

#### load ( /*object*/ Preset )  
Usage: Loads the given `Preset` into `UiPreset`  
Returns `object`: Copy of `UiPreset`

#### save ( /*integer*/ positionIndex )  
Usage: Saves `UiPreset` into `presets`  
Optionally you can define it's position in the `presets` array.  
Negative numbers are calculated from the back  
Returns `array`: Copy of `presets`

#### get ( )  
Usage: Get `UiPreset`  
Returns `object`: A copy of `UiPreset`

#### getProp ( /*string*/ propName )  
Usage: Get a property from `UiPreset`  
Returns `var`: The value of requested property of `UiPreset` or `undefined`. 

#### setProp ( /*string*/ propName, /*anything*/ value )  
Usage: Set property of `UiPreset` with `propName` to `value`  
Returns `var`: A copy of the set property value or `undefined`. 

## Presets
Handler for `presets` array

#### get ( ) 
Usage: Get a copy of the `presets`  
Returns `array`: A copy of `presets`  

