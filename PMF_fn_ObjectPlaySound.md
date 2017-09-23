## Description
Let's a custom object play sound hearable for all players.
## Dependencies
Sounds must be configured in the missions description.ext
## Parameters
**sound:** In "", as configured in the description.ext

**object:** Object where the sound should be played from. Can either be a variable or a syntax like `player`
## Usage
`["SirenPMC",player] remoteExecCall ["PMF_fn_ObjectPlaySound"]`