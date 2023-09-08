In our VIO-BECTI you have a lot options to setup you mission you've like to play, make it easier or harder, if you have a very good server you can let more units spawn and so on. But before you can set it up this you have to know how to setup a Arma3 server from scratch, these two links will tell you everyting about that.

1. Basic Arma3 server setup required: https://community.bistudio.com/wiki/Arma_3:_Dedicated_Server
2. For a advanced server config you need to have knowledge about this parts: https://community.bistudio.com/wiki/Arma_3:_Server_Config_File

# BECTI Vanilla
The vanilla setup you can use for the other versions too. WW2 and Cold-War have some specific thing more added, but the vanilla parameters are the same.

## PERSIST: Mode
Set the amount of saves you will store on your server, from one single save for ALL VIO-BECTIs (you've better use the reset for new missions) up to store every map and ara in a single save. All saves got stored in the server.vars.armaprofile file locates same as this file: https://community.bistudio.com/wiki/server.armaprofile
- -3 "Reset (1 Save for each mission)"
- -2 "Reset (1 Save for each era VIO-BECTI-Vanilla)"
- -1 "Reset (1 Save for all VIO-BECTIs)"
- 0 default "Disabled"
- 1 "Enabled (1 Save for all VIO-BECTIs)"
- 2 "Enabled (1 Save for each era VIO-BECTI-Vanilla)"
- 3 "Enabled (1 Save for each mission)"

default: `CTI_PERSISTANT = 0;`

## PERSIST: Save periode in seconds
Simply sets the periode the save should sheduled (but can be delayed on larger serverload)
- 300 "5min"
- 600 "10 min"
- 900 "15 min"
- 1200 "20 min"
- 1500 "25 min"
- 1800 "30 min"
- 2700 "45 min"
- 3600 "60 min"

default: `CTI_SAVE_PERIODE = 900;`

