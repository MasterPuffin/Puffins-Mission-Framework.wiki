## Description
Reduces the volume of effects like gunfire.
## Dependencies
None
## Parameters
**insert:** true / false 
## Usage
First time it's called with the `true` parameter it will reduce the sounds. Every other time called with `true` will toggle the sounds between 5% and 20%. Calling it with `false` will turn the sounds back to 100%.
### Example
`[true] call PMF_fn_PlayerEarplugs`

`[false] call PMF_fn_PlayerEarplugs`