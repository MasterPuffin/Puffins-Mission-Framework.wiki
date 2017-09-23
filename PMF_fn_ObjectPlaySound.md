## Description
Let's a custom object play sound hearable for all players.
## Dependencies
Sounds must be configured in the missions description.ext
## Parameters
**sound:** In "", as configured in the description.ext

**object:** Object where the sound should be played from. Can either be a variable or a syntax like `player`
## Usage
### Example
`["SirenPMC",_vehicle] remoteExecCall ["PMF_fn_ObjectPlaySound"]`

`["Explosion",cursortarget] remoteExecCall ["PMF_fn_ObjectPlaySound"]`