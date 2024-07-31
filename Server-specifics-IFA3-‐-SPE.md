
## IFA3 - SPE setup
- 0 "IFA3 only"
- 1 "IFA3 + SPE"
- 2 "SPE only"

default IFA3: `CTI_IFA_NEW = 0;`
default SPE: `CTI_IFA_NEW = 2;`
* apply after loading: YES, but can cause issues if disabled units stored in the save!

## German Side
- -1 "deactivated"
- 0 "BLUFOR (West)"
- 1 "OPFOR (East)"
- 2 "GUER (Independent)"

default: `CTI_GER_SIDE = 0;`
* apply after loading: YES, but can cause issues if disabled units stored in the save!

## Soviet Side
- -1 "deactivated"
- 0 "BLUFOR (West)"
- 1 "OPFOR (East)"
- 2 "GUER (Independent)"

default IFA3: `CTI_SOV_SIDE = 1;`
default SPE: `CTI_SOV_SIDE = -1;`
* apply after loading: YES, but can cause issues if disabled units stored in the save!

## US Side
- -1 "deactivated"
- 0 "BLUFOR (West)"
- 1 "OPFOR (East)"
- 2 "GUER (Independent)"

default IFA3: `CTI_US_SIDE = 2;`
default SPE: `CTI_US_SIDE = 1;`
* apply after loading: YES, but can cause issues if disabled units stored in the save!

## UK Side
- -1 "deactivated"
- 0 "BLUFOR (West)"
- 1 "OPFOR (East)"
- 2 "GUER (Independent)"

default IFA3: `CTI_UK_SIDE = 2;`
default SPE: `CTI_UK_SIDE = -1;`
* apply after loading: YES, but can cause issues if disabled units stored in the save!

## FR Side (SPE cDLC needed)
- -1 "deactivated"
- 0 "BLUFOR (West)"
- 1 "OPFOR (East)"
- 2 "GUER (Independent)"

default: `CTI_FR_SIDE = -1;`
* apply after loading: YES, but can cause issues if disabled units stored in the save!

## INDEPENDENT Town Nation 
change for easyer town defending or all nations are seperated into EAST and WEST   
!!! Attention, take care that townsmode set to 50:50 if option 2 is set and no nation on INDEPENDENT !!!
- 0 "FFI - very easy [IFA3 / SPE]"
- 1 "Polish Units - easy [IFA3 needed]"
- 2 "3rd Party (needs one Side on GUER or set 50:50 at townsmode)"

default: `CTI_GUER_TOWNS = 2;`
* apply after loading: YES, but can cause issues if disabled units stored in the save!

## BLUFOR (West) Town Nation
change the defending Town Units | only needed if 2 nations at one side
- -1 "no changes"
- 0 "Germany"
- 1 "Soviet Red Army"
- 2 "US Army"
- 3 "UK Army"
- 4 "FR Army"

default: `CTI_GUER_TOWNS = -1;`
* apply after loading: YES, but can cause issues if disabled units stored in the save!

## OPFOR (East) Town Nation
change the defending Town Units | only needed if 2 nations at one side
- -1 "no changes"
- 0 "Germany"
- 1 "Soviet Red Army"
- 2 "US Army"
- 3 "UK Army"
- 4 "FR Army"

default: `CTI_EAST_TOWNS = -1;`
* apply after loading: YES, but can cause issues if disabled units stored in the save!

## BLUFOR (West) Player+AI Nation
change the startup Loadout and AI Units | only needed if 2 nations at one side
- -1 "no changes"
- 0 "Germany"
- 1 "Soviet Red Army"
- 2 "US Army"
- 3 "UK Army"
- 4 "FR Army"

default: `CTI_WEST_AI = -1;`
* apply after loading: YES, but can cause issues if disabled units stored in the save!

## OPFOR (East) Player+AI Nation
change the startup Loadout and AI Units | only needed if 2 nations at one side
- -1 "no changes"
- 0 "Germany"
- 1 "Soviet Red Army"
- 2 "US Army"
- 3 "UK Army"
- 4 "FR Army"

default: `CTI_EAST_AI = -1;`
* apply after loading: YES, but can cause issues if disabled units stored in the save!

## Main Camo
- 0 "Standard"
- 1 "Winter"
- 2 "Desert"
- 3 "All active (Main = Standard)"

default: `CTI_CAMO_ACTIVATION = 0;`
* apply after loading: YES

## FLAG: Flagtexture of the West-Side
Changes the flagtextures of camps and depots for all towns hold by this side.
- 0 "Standard Blue"
- 1 "German Wehrmacht"
- 2 "USSR"
- 3 "USA"
- 4 "Great Britain"

default: `CTI_WEST_FLAG = 0;`
* apply after loading: YES

## FLAG: Flagtexture of the East-Side
Changes the flagtextures of camps and depots for all towns hold by this side.
- 0 "Standard Blue"
- 1 "German Wehrmacht"
- 2 "USSR"
- 3 "USA"
- 4 "Great Britain"

default: `CTI_EAST_FLAG = 0;`
* apply after loading: YES

## FLAG: Flagtexture of the Independent-Side
Changes the flagtextures of camps and depots for all towns hold by this side.
- 0 "Standard Blue"
- 1 "German Wehrmacht"
- 2 "USSR"
- 3 "USA"
- 4 "Great Britain"

default: `CTI_GUER_FLAG = 0;`
* apply after loading: YES
