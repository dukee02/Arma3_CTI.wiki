Serversetup and param description

Basic Arma3 server setup required: https://community.bistudio.com/wiki/Arma_3:_Dedicated_Server

For a advanced server config you need to have knowledge about this parts: https://community.bistudio.com/wiki/Arma_3:_Server_Config_File

# BECTI Vanilla
## CTI_PERSISTANT "PERSIST: Mode"
- -3 "Reset (1 Save for each mission)"
- -2 "Reset (1 Save for each era VIO-BECTI-Vanilla)"
- -1 "Reset (1 Save for all VIO-BECTIs)"
- 0 default "Disabled"
- 1 "Enabled (1 Save for all VIO-BECTIs)"
- 2 "Enabled (1 Save for each era VIO-BECTI-Vanilla)"
- 3 "Enabled (1 Save for each mission)"

`CTI_PERSISTANT = 0;`

## CTI_SAVE_PERIODE  "PERSIST: Save periode in seconds"
- 300 "5min"
- 600 "10 min"
- 900 "15 min"
- 1200 "20 min"
- 1500 "25 min"
- 1800 "30 min"
- 2700 "45 min"
- 3600 "60 min"

`CTI_SAVE_PERIODE = 900;`

