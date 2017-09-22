# UiPreset

Extends [[Preset]]

A special `Preset` that is not part of the user `Presets` but rather a _session state_ for the user interface to manipulate.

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