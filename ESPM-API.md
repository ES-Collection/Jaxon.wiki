# Widget
An GUI widget (SUI `Group`) containing a dropdown loaded with presets, load/save button, and all functionality needed. This group can be loaded into a SUI `Window`, `Dialog`, `Group` or `Panel`.

#### create ( SUI_Group )
Usage: Creates a new Widget into given SUI group or panel  
Example: `Jaxon.Widget.create( myWindow.presetGroup )`  
Returns `object`: Reference to Widget  


# Preset
A data controller for each `Preset`.

#### get ( )  
Usage: Get `this_Preset`  
Returns `object`: A copy of the `this_Preset`

#### load ( )  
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

#### save ( )  
Usage: Save `this_Preset` to `presets`  
Returns `undefined`: Nothing

#### reset ( )  
Usage: Reset `UiPreset` to `standardPreset`  
Returns `object`: `this_Preset`

#### loadIndex ( index )  
Usage: Loads `Preset` at `Presets[index]` into `UiPreset`  
Example: Pass on `selectedIndex` of your Presets dropdown created by `Presets.getPropList('name')`  
Returns `boolean`: success


# Presets
Handler for `presets` array

#### get ( ) 
Usage: Get a copy of the `presets`  
Returns `array`: A copy of `presets`  

#### getByKey ( /*string*/ key, /*anything*/ val )  
Usage: Get `preset` by `key` - `val` match  
Returns `object`: `Preset` or `false`

#### getByIndex ( /*integer*/ position )  
Usage: Get `preset` by index in `presets` array  
Returns `object`: `Preset` or `false`

#### getPropList ( /*string*/ key )  
Usage: Get array of selected `key` value of all `presets`  
Returns `array`: Notifies user if key does not exist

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

#### addUnique ( /*Object*/ Preset, /*string*/ key, /*object*/ options )  
Usage: Saves `Preset` into `presets` but removes any presets with given `key` `val` match first  
Optionally you can define it's position in the `presets` array in `options.position`.  
Returns `boolean`: success

#### remove ( /*integer*/ positionIndex )  
Usage: Removed `Preset` with index from `presets`  
Optionally you can define it's position in the `presets` array.  
Negative numbers are calculated from the back  
Returns `array`: Copy of `presets`

#### overwriteIndex ( /*integer*/ positionIndex, /*object*/ this_Preset )  
Usage: Overwrites `Preset` with index from `presets` with `this_Preset`  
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

#### removeFromDisk ()
Usage: Removes the presetsFile from userData folder    
Returns `boolean`: Success  

