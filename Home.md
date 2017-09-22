Welcome to the ExtendScript Preset Manager Wiki!

## Assumptions
### A `Preset` is an `Object`
`Presets` are `Objects` collected in an `Array`

### All values in a `Preset` are defined
Never set a `Preset` value to `undefined`. Use `null` instead.

### We only use `JSON` supported data types
JavaScript syntax defines several native data types that are not included in the JSON standard: `Map`, `Set`, `Date`, `Error`, `Regular Expression`, `Function`, `Promise`, and `undefined`. These JavaScript data types must be represented by some other data format.