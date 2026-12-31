# Assets and licences
| Used for | Asset | Source | Licence |
| --- | --- | --- | --- |
| Great tree and background trees | Island Tree 02 | https://polyhaven.com/a/island_tree_02 | CC0 |
| Grass-covered soil | Forrest Ground 01 | https://polyhaven.com/a/forrest_ground_01 | CC0 |
| Path | Forest Ground 04 | https://polyhaven.com/a/forest_ground_04 | CC0 |
| Ferns | Fern 02 | https://polyhaven.com/a/fern_02 | CC0 |
| Dandelions | Dandelion 01 | https://polyhaven.com/a/dandelion_01 | CC0 |
| Broad-leaved weeds | Weed Plant 02 | https://polyhaven.com/a/weed_plant_02 | CC0 |
| Nettles | Nettle Plant | https://polyhaven.com/a/nettle_plant | CC0 |
| Slender background trees | Tree Small 02 | https://polyhaven.com/a/tree_small_02 | CC0 |
| The giant's bones | Rock Pitted Mossy | https://polyhaven.com/a/rock_pitted_mossy | CC0 |
| Stones | Rock Moss Set 02 | https://polyhaven.com/a/rock_moss_set_02 | CC0 |
| Fallen branches | Dry Branches Medium 01 | https://polyhaven.com/a/dry_branches_medium_01 | CC0 |

Grass blades, flowers, the giant's bones, sky and terrain are generated in code.

## Fighters
Built by `tools/build-fighters.mjs`. Everything below is CC0.
- Body, joints and weights: MakeHuman base mesh, github.com/makehumancommunity/makehuman (assets are CC0; none of its AGPL code is used)
- Boots: "male_boots" by culturalibre, MakeHuman asset pack Shoes 01
- Sword of the Duellist: made in code (`src/world/fighter.js`)
- Cloth and leather: "Caban", "Rough Linen", "Fabric Leather 02", Poly Haven
- Mail: "Chainmail002", ambientCG
- Clothes, armour, hood, cloaks, the wanderer's sword: our own

## Movement
Retargeted onto our own skeleton by `tools/build-moves.mjs`. CC0.
- Universal Animation Library 1 and 2 (Standard), Quaternius, https://quaternius.com/packs/universalanimationlibrary.html

## Corrow
All CC0, from Poly Haven (https://polyhaven.com/a/ and the name). Prepared by `tools/build-city.mjs`.
- Stone, ground and wood: medieval_blocks_03, castle_wall_slates, cobblestone_floor_04, monastery_stone_floor, roof_slates_03, weathered_planks, raw_plank_wall, clay_plaster, marble_cliff_05
- Things: wooden_lantern_01, wine_barrel_01, wooden_crate_01, wooden_bucket_01, wicker_basket_01, large_castle_door, wooden_stool_02, stone_fire_pit, wooden_table_02, fir_sapling_medium
- Houses, keep, lift, bell, stalls and banners: made in code (`src/world/corrow/`)
- Townspeople: 29 people built by `tools/build-folk.mjs` from `src/data/folk.json`. Bodies, ages and faces: MakeHuman base mesh and targets (CC0). Boots: "male_boots" as above. Clothes, armour, hair, beards and the cloth weaves (`weaves.webp`), the painted hair strands and skin pores (`strands.webp`, `pores.webp`), the shopkeepers' fitted clothes, boots and tools (`tools/keeper.mjs`): our own. Moved by the Universal Animation Library

## Sounds
Cut and packed by `tools/build-sounds.mjs`. All CC0, from OpenGameArt and Freesound. No sound is generated in code.
- Sword swings and clashes: "20 Sword Sound Effects", StarNinjas, https://opengameart.org/content/20-sword-sound-effects-attacks-and-clashes
- Body blows: "37 hits/punches", Independent.nu, https://opengameart.org/content/37-hitspunches
- Knocks: "Thwack Sounds", https://opengameart.org/content/thwack-sounds
- Footsteps: "Fantozzi's Footsteps (Grass/Sand & Stone)", https://opengameart.org/content/fantozzis-footsteps-grasssand-stone
- Armour and stones: "80 CC0 RPG SFX", https://opengameart.org/content/80-cc0-rpg-sfx
- Birds and leaves: "Forest Ambience", https://opengameart.org/content/forest-ambience
- From Freesound (preview quality; each page checked as CC0 on 2026-12-30):
  - "Combat Whooshes", EminYILDIRIM, https://freesound.org/s/535359/
  - "Weapon Swings - Variations", SecureSubset, https://freesound.org/s/784302/
  - "Arrow Impact", Twisted_Euphoria, https://freesound.org/s/205938/
  - "Arrow Impact", omerbhatti34, https://freesound.org/s/521552/
  - "Bow Impact", EminYILDIRIM, https://freesound.org/s/536066/
  - "Arrow_Hit_1", Mythmazter, https://freesound.org/s/708223/
  - "ARROW_WOOD_IMPACT_SINGLE_ARCHERY_01", JoeDinesSound, https://freesound.org/s/534956/
  - "Whoosh (Clothing Drag)", JonasTisell, https://freesound.org/s/496188/
  - "Jacket/Cloth Rustle 9", brandondelehoy, https://freesound.org/s/494797/
  - "Whoosh Bamboo 1", Sadiquecat, https://freesound.org/s/706676/
  - "iron whoosh", squidge316, https://freesound.org/s/443466/
  - "Short Wind/Air Woosh", NIKOKnecht, https://freesound.org/s/569109/
  - "Whip woosh", ErikCruzDev, https://freesound.org/s/735907/
  - "Sword Unsheathe", SecureSubset, https://freesound.org/s/788532/
  - "unsheath_sword.wav", Qat, https://freesound.org/s/107589/
  - "Sword Tap", Foxfire-, https://freesound.org/s/844258/
  - "LASTING DEEP METALLIC BOOM", ROHHSADOTCOM, https://freesound.org/s/826217/
  - "singing bowl strike sound", inoshirodesign, https://freesound.org/s/271370/
  - "ESE - WHOOSH - CALM - Fire Flame", EpicSoundEffects, https://freesound.org/s/475879/
  - "Deep Boom Hit", Ontrar-dd, https://freesound.org/s/882994/
  - "Collision", qubodup, https://freesound.org/s/812593/
  - "AAD SWORD FALL ON DIRT", AwenAudio, https://freesound.org/s/815415/
  - "Swords Clash - High Quality #2", Christopherderp, https://freesound.org/s/364530/
  - "Single Sword Clash", FunWithSound, https://freesound.org/s/361482/
  - "Sword clash 1", spycrah, https://freesound.org/s/471095/
  - "Middle Ages War Cry 3", joelcarrsound, https://freesound.org/s/521831/
  - "Creature Roar", Jofae, https://freesound.org/s/354182/
  - "Monster - deep growl", Aegersum, https://freesound.org/s/344903/

## Interface
- Icons: game-icons.net set (npm `@iconify-json/game-icons`), CC BY 3.0, by Lorc, Delapouite and contributors. Recoloured. Credit is shown in the game's settings. Picked by `tools/build-icons.mjs`
- Lettering: Alegreya Sans and Alegreya SC by Juan Pablo del Peral, SIL Open Font License 1.1 (npm `@fontsource`)
- Portraits: painted by the game from its own models
- Icons `grave`, `mirror`, `reap`, `wardwake` and `abilities`: our own drawings
- The Bladesworn's seven swords: our own shapes, built in `src/world/swords.js`

The Windows launcher runs on Electron 45.8.3 (MIT), with Chromium and FFmpeg inside it; their licences travel in its folder. Its title picture is a view of our own city. Its icon is the dandelion from game-icons.net (CC BY 3.0), recoloured.

- Sharpening method: AMD FidelityFX RCAS (MIT), rewritten in `src/world/sharpen.js`. Loading pictures: shots of the game itself.

## The Underwood
- Bark, ground and rock: japanese_cedar_bark, tree_bark_03, forest_ground_04, mossy_rock, Poly Haven, CC0 (https://polyhaven.com/a/ and the name)
- Trees, roots, cottage, camp: made in code (`src/world/underwood/`)
- Barkhound, Reacher, Lampwick, the Hollow Hart: our own, sculpted by `tools/beasts.py` and packed by `tools/build-beasts.mjs`. All movement is made in code
- Sounds: cut and packed by `tools/build-wood-sounds.mjs`. All from Freesound (preview quality; each page checked as CC0 on 2026-12-31):
  - nickyg11p, https://freesound.org/s/390851/
  - abhisheky948, https://freesound.org/s/625501/
  - SpaceJoe, https://freesound.org/s/483176/
  - SpaceJoe, https://freesound.org/s/485684/
  - AuDRoger, https://freesound.org/s/471145/
  - AuDRoger, https://freesound.org/s/471144/
  - AuDRoger, https://freesound.org/s/471208/
  - genel, https://freesound.org/s/399186/
  - NaturesTemper, https://freesound.org/s/398430/
  - Kingcornz, https://freesound.org/s/378334/
  - renprowler, https://freesound.org/s/865970/
  - qubodup, https://freesound.org/s/827539/
  - qubodup, https://freesound.org/s/743078/
  - qubodup, https://freesound.org/s/867459/
  - Department64, https://freesound.org/s/95262/
  - itinerantmonk108, https://freesound.org/s/683956/
  - kyles, https://freesound.org/s/452109/
  - kyles, https://freesound.org/s/452570/
  - deleted_user_2104797, https://freesound.org/s/164472/
  - Bini_trns, https://freesound.org/s/354103/
  - EricsSoundschmiede, https://freesound.org/s/669457/
  - LamaMakesMusic, https://freesound.org/s/403646/
  - AKkingStudio, https://freesound.org/s/784770/
  - Mafon2, https://freesound.org/s/414693/
  - CaptainYulef, https://freesound.org/s/638611/
  - LiezelDippenaar, https://freesound.org/s/707538/
  - modusmogulus, https://freesound.org/s/787925/
  - JeffPearson, https://freesound.org/s/849840/
  - minituffy, https://freesound.org/s/385965/
  - ozymandias37, https://freesound.org/s/869103/
  - Kinoton, https://freesound.org/s/494071/
  - Breviceps, https://freesound.org/s/445109/
  - Breviceps, https://freesound.org/s/445968/
  - Breviceps, https://freesound.org/s/447928/
  - hotpin7, https://freesound.org/s/840042/
  - michael_grinnell, https://freesound.org/s/464428/
  - starakaj, https://freesound.org/s/150366/
  - werneristes, https://freesound.org/s/548211/
  - Zabuhailo, https://freesound.org/s/145512/
  - TheKingOfGeeks360, https://freesound.org/s/827111/
  - lwdickens, https://freesound.org/s/263489/
  - rombart, https://freesound.org/s/186748/
  - Robo9418, https://freesound.org/s/841834/
  - nathanaelj83, https://freesound.org/s/145242/
  - coffeemakessounds, https://freesound.org/s/849638/
  - squareal, https://freesound.org/s/237391/
  - HunteR4708, https://freesound.org/s/256799/
  - NickTayloe, https://freesound.org/s/813328/
  - gis_sweden, https://freesound.org/s/425141/
  - PKCubed, https://freesound.org/s/826092/
  - Danjocross, https://freesound.org/s/546237/
  - marc.om, https://freesound.org/s/804853/
  - georgesavic, https://freesound.org/s/593472/
  - Magnesus, https://freesound.org/s/729440/

## Code
- `src/world/taau.js`: three.js's TAAUNode (MIT, Copyright three.js authors), changed in one place
