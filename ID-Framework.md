## ID Prefixes used:
* `MV_` - almost all object records added by the mod have this prefix, which stands for MassiveVomit, as in, Team MassiveVomit. This is also used as a prefix for mesh file names.
* `GVMJ_` - some object records still contain this prefix, which was the original ID before changing to ‘MV’. Records still using this prefix are some Activators, Books, NPCs, Creatures and Levelled Creatures.
* `DD_` - Objects with the ‘DD_’ prefix are from Legend of Chemua originally. These are the Static objects `DD_3_flora_tree_03_ice`, `DD_3_flora_tree_04_ice` and `DD_3_ice_menhir`, and the Activator `DD_3_wind_snow`

***

## Region IDs:
* `_AC_` - - `MV_AC_T_Cliff_00_DS1_BMSnow02` - -designates ‘Azura’s Coast’/’Sheogorad’ region textures are used. The majority of assets added by the mod utilise this.

***

## Object Types:
* `Cave` - - duh - - `MV_AC_Cave_Boulder_01` - - cave stuff
* `Furn` - - Furniture - - `MV_AC_Furn_DngBarr_Statue_01` - - furniture and clutter
* `I` - - Interior
* `T`/`Terr` - - Terrain - - `MV_AC_T_Cliff_11_DS1_DSSnow` - - large cliffs or rocks to accentuate landscape
* `X` - - Exterior - - `MV_AC_X_Rock_01_ACR` - - Architecture, small to medium sized rocks, or cave entrances
* `FX` - - animated objects
* `Land` - - Landscape - - `MV_SOV_Land_I_UndergrdPassgs_01` - - landscape that has been exported to a mesh using G7’s ‘Export Sphere’

***

## Sets:
* `AC_Cave` - - cave-style meshes using AC rock textures (`tx_ac_rock_01`, `tx_land_darkstone01`, `tx_land_darkstone02`)
* `DngBarr` - - ‘Dungeon Barrow’ - - `MV_AC_X_DngBarr_Block_01` - - for Nord Barrows
* `DngBarrFort` - - ‘Dungeon Barrow Fort’ - - `MV_AC_X_DngBarrFort_Wall_01` - - Fort variant of ancient Nord ruins, complimentary to the barrow set
* `T_Tile` - - ‘Terrain Tile’ - - `MV_AC_T_Tile_S_03_Gravel` - - fake landscape meshes. These should be used sparingly in exteriors as you cannot add vertex painting under objects placed on them, but this is less of a concern in interiors where dark ambient lighting mitigates this
* `T_Mound` - - ‘Terrain Mound’ - - `MV_AC_T_Mound_DS2_DSGrass_04` - - Similar to cliff meshes, without a caspering backside to the mesh
* `T_CliffTile` - - ‘Cliff Tile’ - - `MV_AC_T_CliffTile_DS1_A_1` - - Cliffs designed to snap together using gridsnap
* `T_Boulder` - - Terrain Boulder - - `MV_AC_T_Boulder_DS1_DSGrasSn_07` - - unlike regular boulders, these boulders have a layer of grass or snow on top of them.
* `T_Bridge` - - Terrain Bridge - - `MV_AC_T_Bridge_01_DS2_DSGrass` - - Similar to rock arches in the West Gash, these should be use sparingly for effect


***

## IDs with Texture Names - List of Abbreviations:
SoV’s approach to landscape design is to make Static terrain objects blend in as much as possible to the landscape they are placed on, so Static terrain sets come in a wide variety of texture variants. For ease of use, the names of textures used are abbreviated and included in the IDs:

### AC Darkstone textures:
These two textures are the mainstays of Azura’s Coast and Sheogorad. SoV assets differentiate whether they use DS1 or DS2, often in conjunction with another texture: e.g., `MV_AC_T_Cliff_01_DS1_DSGrass` uses DS1 for the cliffside and `DSGrass` (see below) for the clifftop.
* `DS1` - - `tx_land_darkstone01`
* `DS2` - - `tx_land_darkstone02`


### Other AC texture abbreviations
* `ACR` - - `tx_ac_rock_01` - - the rock texture used on vanilla `terrain_rock_ac` meshes
* `BMSnow02` - - `Tx_BM_snow_02` - - a Bloodmoon texture, this is the main snow texture used on SoV AC terrain cliffs, mounds and boulders
* `DSGrass` - - `tx_land_darkstone_grass` - - rocky grass texture
* `DSGrassSn` - - `tr_darkst_snow04` - - TR snowy variant of `tx_land_darkstone_grass`
* `DSSnow` - - `tr_darkst_snow01` or `tr_darkst_snow02` - - The snowy variants of DS1 and DS2. Which version they are depends on whether `DS1_` or `DS2_` precedes `DSSnow` in the ID, e.g. `MV_AC_T_Cliff_00_DS1_DSSnow’
* `DirtGrass1` - - `tx_ac_dirt_grass_01` - - used in SoV to represent mossy earth in exteriors
* `DirtGrass2` - - `tx_ac_dirt_grass_02` - - used in SOV to represent mossy or marsh-like earth in exteriors (by the coasts), or to represent mossy earth in cave interiors like OAAB does with `AB_In_CaveMoldFerns01`
* `WGScrub` - - `tx_scrubplain_01` - - This land texture is used in both AC/SG and West Gash for grassy plains
* `WGScrubSn` - - `tr_wg_scrubsnow` - - TR snowy variant of `tx_scrubplain_01` used around Nivalis.
* `Gravel` - - `tx_land_darkgravel` - - AC gravel texture used on coasts and occasionally roads. SoV also uses this for paths in cave interiors
* `GravelSnow` - - `GVMJ_AC_DkGrvl_Snw` - - SoV snowy variant of `tx_land_darkgravel`