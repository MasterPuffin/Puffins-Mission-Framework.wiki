## Description
Spawns a vehicle with a custom texture at a marker or at the players position. Also sets the vehicles `PMF_var_VehicleType` Variable (needed for emergency lights and sounds).
## Dependencies
Vehicles and skins have to be configured in the `PMF\vehicle\fn_CustomSpawn.sqf` file. Classnames can be found [here](https://community.bistudio.com/wiki/Arma_3_CfgVehicles_WEST).
## Parameters
**destination:** Either a marker variable or `me` to spawn the vehicle at the players position.
## Usage
### Example
`["me","Jeep"] call PMF_fn_VehicleCustomSpawn`

`[_spawn3,"SUV"] call PMF_fn_VehicleCustomSpawn`