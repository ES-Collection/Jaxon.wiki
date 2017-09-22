# Widget
An GUI widget (SUI `Group`) containing a dropdown loaded with presets, load/save button, and all functionality needed. This group can be loaded into a SUI `Window`, `Dialog`, `Group` or `Panel`.

### attachTo ( SUI_Group )
Usage: Creates a new Widget into given SUI element  
Example: `Pm.Widget.attachTo( Window, listKeyID, DataPort, *options* )`  
Returns `object`: `Success: Boolean, comment: String`

#### Parameters
_Window_: SUI `Window`, `Dialog`, `Panel` or `Group`

_listKeyID_: The `key` or `id` to to use when filling the dropdown created by the widget.

_DataPort_: An object that references two SUI functions `{ getData: functionRef, renderData: functionRef }`:

1. `getData`: `function` to get preset from SUI
2. `renderData`: `function` that takes a preset as parameter and uses this to populates SUI

_options_: An object to set custom options including: `lockChar`, `newName`, `buttonTextSave`, `buttonTextClear`

### get ( )
Usage: Get `SUI_Preset`  
Returns `object`: An unsaved `Preset` as presented in SUI.  

### activateNew ( )
Usage: Reset Presets Dropdown to `[New Preset]` without changing any SUI data  
Returns `boolean`: `true`  
Note: This command will save `Presets` to disk

### saveUiPreset ( )  
Usage: Save SUI data to `UiPreset`  
Returns `boolean`: `true`  

### savePreset ( /*object*/ options )  
Usage: Save SUI data as `Preset` to `Presets` 
Returns `boolean`: `true`  

#### Parameters
_Options_: An optional object to set options:

1. `updateProps`: `Array` of property names to be updated before saving. (`[name:'New Name']`)  
2. `position`: `Integer` The position to which to save the `Preset` in `Presets`  

### overwritePreset ( /*String*/ key, /*Anything*/ val, /*Object*/ _options_)
Usage: Overwrite `UiPreset` where `Key`:`val` matches in `Presets` 
Returns `boolean`: `true`  
Note: This function saves `Presets` to disk.

#### Parameters
_Options_: An optional object to set options:

1. `position`: `Integer` The position/index to be overwritten in `Presets`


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


# UiPreset
Extends `Preset`  
A special preset that is not part of `presets` for the user interface to manipulate  

### save ( )  
Usage: Save `this_Preset` to `presets`  
Returns `undefined`: Nothing

### reset ( )  
Usage: Reset `UiPreset` to `standardPreset`  
Returns `object`: `this_Preset`

### loadIndex ( index )  
Usage: Loads `Preset` at `Presets[index]` into `UiPreset`  
Example: Pass on `selectedIndex` of your Presets dropdown created by `Presets.getPropList('name')`  
Returns `boolean`: success


# Presets
Handler for `presets` array

### get ( ) 
Usage: Get a copy of the `presets`  
Returns `array`: A copy of `presets`  

### getByKey ( /*string*/ key, /*anything*/ val )  
Usage: Get `preset` by `key` - `val` match  
Returns `object`: `Preset` or `false`

### getByIndex ( /*integer*/ position )  
Usage: Get `preset` by index in `presets` array  
Returns `object`: `Preset` or `false`

### getPropList ( /*string*/ key )  
Usage: Get array of selected `key` value of all `presets`  
Returns `array`: Notifies user if key does not exist

### reset ( )  
Usage: Reset `presets` to `standardPresets`  
Returns `undefined`: Nothing

### load ( /*array*/ presets )  
Usage: Loads the given `presets` into `presets`  
Returns `object`: Copy of `presets`

### add ( /*Object*/ Preset, /*Object*/ Options )  
Usage: Save a `Preset` into `presets`  

#### Parameters
1. Preset: `Object` The `Preset` to be saved into `presets`.

2. Options: `Object` An optional object to set options:  
2.1 `position`: `Integer` The position/index in `Presets` (Negative numbers are calculated from the back)  
2.2 `temporary`: `Boolean` Setting this to `True` tells ESPM to not save the preset to disk when `saveToDisk` is called.

### addUnique ( /*Object*/ Preset, /*string*/ key, /*object*/ options )  
Usage: Saves `Preset` into `presets` but removes any presets with given `key` `val` match first  
Optionally you can define it's position in the `presets` array in `options.position`.  
Returns `boolean`: success

### remove ( /*integer*/ positionIndex )  
Usage: Removed `Preset` with index from `presets`  
Optionally you can define it's position in the `presets` array.  
Negative numbers are calculated from the back  
Returns `array`: Copy of `presets`

### overwriteIndex ( /*integer*/ positionIndex, /*object*/ this_Preset )  
Usage: Overwrites `Preset` with index from `presets` with `this_Preset`  
Returns `array`: Copy of `presets`

### removeWhere ( /*string*/ key, /*Anything*/ val )  
Usage: Remove any `Preset` that contains `key` - `val` match  
Returns `boolean`: Success

### saveToDisk ( )  
Usage: Saves `presets` to userData folder on disk    
Returns `boolean`: Success  

### loadFromDisk ( )  
Usage: Loads `presets` from userData folder into `presets`    
Returns `boolean`: Success  

### removeFromDisk ()
Usage: Removes the presetsFile from userData folder    
Returns `boolean`: Success  

