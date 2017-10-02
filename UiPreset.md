# UiPreset

Extends [[Preset]]

A special `Preset` that is not part of the user `Presets` but rather a _session state_ for the user interface to manipulate.

### save ( )  
Usage: Save `this_Preset` to `presets`  
Returns `undefined`: Nothing

### reset ( )  
Usage: Reset `UiPreset` to `standardPreset`  
Returns `object`: `this_Preset`

### loadIndex ( index, options )  
Usage: Loads `Preset` at `Presets[index]` into `UiPreset`
Example: Pass on `selectedIndex` of your Presets dropdown created by `Presets.getPropList('name')`  
Returns `boolean`: success

#### Parameters
_Options_: An optional object to set options:

1. `soft`: `Boolean` if set to `true` this will load the preset in memory without updating the UI by calling the `dataPort` 
