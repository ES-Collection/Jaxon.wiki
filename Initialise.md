# Initialise 
Create a new instance of ExtendScript Preset Manager:

`var Pm = new presetManager(presetsFileName, standardPresets, *TemplatePreset*);`

It takes the following arguments:

1. **presetsFileName**: `String`: Required, The file name you want to create in the user-data folder
2. **standardPresets**: `Array`: Required, An array filled with `Preset` objects
3.  **TemplatePreset**: `Object`: Optional, A template `Preset` object used as the default (If user wants to clear the fields). If not supplied TemplatePreset will be popped from `standardPresets`.

After initialisation we are ready to load, save and manipulate presets.