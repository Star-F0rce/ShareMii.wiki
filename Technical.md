# .ltd Info
## About
This page documents the patterns of the .ltd files exported by the program. Most of it can be used as a hexpat in ImHex if you'd like to see it visually.
## Current Version
ShareMii ltd Version 3:\
u32 ShareMiiHeader @ 0x00;\
u32 RawMiiData[39] @ 0x04;\
u32 Mii_CharacterParam_Sociability @ 0xA0;\
u32 Mii_CharacterParam_Audaciousness @ 0xA4;\
u32 Mii_CharacterParam_Activeness @ 0xA8;\
u32 Mii_CharacterParam_Commonsense @ 0xAC;\
u32 Mii_CharacterParam_Gaiety @ 0xB0;\
u32 Mii_Voice_Formant@ 0xB4;\
u32 Mii_Voice_Speed@ 0xB8;\
u32 Mii_Voice_Intonation@ 0xBC;\
u32 Mii_Voice_Pitch@ 0xC0;\
u32 Mii_Voice_Tension@ 0xC4;\
u32 Mii_Voice_PresetType@ 0xC8;\
u32 Mii_MiiMisc_FaceInfo_Gender@ 0xCC;\
u32 Mii_Name_PronounType@ 0xD0;\
u32 Mii_MiiMisc_ClothInfo_ClothStyle@ 0xD4;\
u32 Mii_MiiMisc_BirthdayInfo_Year@ 0xD8;\
u32 Mii_MiiMisc_BirthdayInfo_Day@ 0xDC;\
u32 Mii_MiiMisc_BirthdayInfo_DirectAge@ 0xE0;\
u32 Mii_MiiMisc_BirthdayInfo_Month@ 0xE4;\
u16 MiiName[32] @ 0xE8;\
u16 MiiNamePronounced[64] @ 0x128;\
u32 MiiSexuality@ 0x1A8;\
u32 Canvas Header (A3A3A3A3)\
variable Facepaint canvas\
u32 Ugc Header (A4A4A4A4)\
variable Facepaint Ugc