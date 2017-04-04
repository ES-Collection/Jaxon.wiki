# Jaxon API

## UiPreset
Handler for a single preset for manipulation.

#### reset ( )  
Usage: Reset `UiPreset` to standard `Template` given to Jaxon  
Returns `undefined`: Nothing

#### get ( )  
Usage: Get `UiPreset`  
Returns `object`: A copy of `UiPreset`

#### getProp ( /*String*/ propName )  
Usage: Get a property from `UiPreset`  
Returns `var`: The value of requested property of `UiPreset` or `undefined`. 

#### setProp ( /*String*/ propName, /*Anything*/ value )  
Usage: Set property of `UiPreset` with `propName` to `value`  
Returns `var`: A copy of the set property value or `undefined`. 

## presets
Handler for array of presets

#### get ( ) 
Usage: Get a copy of the `presets`  
Returns `array`: A copy of `presets`  

