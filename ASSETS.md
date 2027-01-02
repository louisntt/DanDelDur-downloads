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
- The hero seen close up (`tools/build-hero.mjs`, `tools/gear/hero.mjs`; `public/assets/hero/`): body, eyes and face targets from the MakeHuman base mesh as above. His skin is painted by our own tool over "middleage_lightskinned_male_diffuse" from the MakeHuman system assets (Data Collection AB, Joel Palmius, Jonas Hauquier; makehumancommunity.org). Licence: "This asset was explicitly released as CC0 in september 2020". Hair, beard, brows, lashes, scar and all clothes: our own.
- The person everybody plays (`tools/build-hero.mjs own`; `public/assets/own/`): MakeHuman base mesh as above. Skin painted by our own tool over "young_lightskinned_male_diffuse"; the hair is the mesh and picture "short02" under single strands of our own; brows are the mesh and picture "eyebrow004". All three from the MakeHuman system assets (Data Collection AB, Joel Palmius, Jonas Hauquier; makehumancommunity.org). Licence, written in the files themselves: "This asset was explicitly released as CC0 in september 2020". Linen shirt, rope, trousers and wound shoes (`tools/gear/plain.mjs`): our own; the shoes are cut from "male_boots" as below.
- Boots: "male_boots" by culturalibre, MakeHuman asset pack Shoes 01
- Sword of the Duellist: made in code (`src/world/fighter.js`)
- Cloth and leather: "Caban", "Rough Linen", "Fabric Leather 02", Poly Haven
- Mail: "Chainmail002", ambientCG
- Clothes, armour, hood, cloaks, the wanderer's sword: our own

## Worn gear
Built by `tools/build-gear.mjs` from `tools/gear/`; the shapes are our own. The surfaces are fetched by `tools/fetch-gear.mjs` and are all CC0.
- Wool: "Caban" and "Poly Wool Herringbone"; linen: "Hessian 380"; leather: "Brown Leather"; hide: "Fabric Leather 02"; bark: "Bark Willow 02"; moss: "Moss Wood", Poly Haven (polyhaven.com)
- Fine patterns of every surface (`public/assets/gear/surfaces-more.webp`, made by `tools/fetch-detail.mjs` and `tools/build-detail.py`): "Rough Linen", "White Oak Veneer", "Rough Concrete", Poly Haven (polyhaven.com), CC0; "Scratches 001", "Scratches 005", "Metal 046 B", ambientCG (ambientcg.com), CC0
- Steel: "Metal046B"; mail: "Chainmail002", ambientCG (ambientcg.com)
- Planed oak of shields: "White Oak Veneer", Poly Haven (polyhaven.com)
- Bone, hammer marks, fur, skin, creases, old bronze and chipped paint: our own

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
- Putting armour on (`src/audio/wearing.js`) and the hiss in Tony's tub: no new recordings. Leather, straps, plate and cloth come from the fighting sounds; `air/wear.mp3` holds four cuts from two files of ours that are not loaded everywhere: the hiss (michael_grinnell, https://freesound.org/s/464428/, CC0) out of `wood/cries.mp3` and the small chain links of the lift out of `air/lift.mp3`.
- Places, calls, footsteps, the lift and the echoes of real rooms: cut by `tools/build-airs.mjs` from the list in `tools/sound-sources.json`. From Freesound unless named otherwise (preview quality; each page checked as CC0 on 2026-12-31):
  - "Quill pen writing on hard paper various speed.wav", marcoman89, https://freesound.org/s/194905/ (page checked as CC0 on 2027-01-02)
  - "Multi-Swing Bamboo Staff Weapon Attack", qubodup, https://freesound.org/s/60010/
  - "Raven.mp3", Bidone, https://freesound.org/s/66763/
  - "tree_creak_06.wav", Department64, https://freesound.org/s/95264/
  - "A tree is creaking in the patagonian forest of Argentina in a deep creaky sound. (Argentina, Tierra del Fuego).", felix.blume, https://freesound.org/s/140047/
  - "wade", nathanaelj83, https://freesound.org/s/145242/
  - "Metal Lever 1.aif", timgormly, https://freesound.org/s/151271/
  - "Machetes hit 1.wav", bellick, https://freesound.org/s/151465/
  - "woodpecker3.flac", wjoojoo, https://freesound.org/s/187862/
  - "Knife throw 2.aif", kylepyke, https://freesound.org/s/196563/
  - "footsteps river gravel", Yuval, https://freesound.org/s/205994/
  - "Wind blowing in dry grass, in a field in Texas, USA.", felix.blume, https://freesound.org/s/215853/
  - "Church Clock Strikes 3.wav", JarredGibb, https://freesound.org/s/219050/
  - "wings2.wav", Godowan, https://freesound.org/s/240469/
  - "Corbeau 1.wav", trouxel, https://freesound.org/s/250095/
  - "Footsteps over Wooden Bridge (WAV)", OBXJohn, https://freesound.org/s/253090/
  - "irongate2.WAV", viaaico2013, https://freesound.org/s/263532/
  - "pigeon.wav", squashy555, https://freesound.org/s/319512/
  - "Twig Snap 05.wav", Glitchedtones, https://freesound.org/s/322416/
  - "Distant Waterfall - From Lookout", Yoyodaman234, https://freesound.org/s/348827/
  - "Leather Jacket Wooshes", jtnewlin13, https://freesound.org/s/349863/
  - "Frog croaking sound effect", betterchinese, https://freesound.org/s/354132/
  - "Paper Fold.MP3", FunWithSound, https://freesound.org/s/367683/
  - "wglass2.wav", tkimura9, https://freesound.org/s/368775/
  - "Carnarvon 3.wav", franeknflute, https://freesound.org/s/379909/
  - "Woodpigeons flying.wav", BeeProductive, https://freesound.org/s/386399/
  - "Footsteps_On_Dirt.wav", lzmraul, https://freesound.org/s/389454/
  - "Frogs croaking.wav", Kamix0, https://freesound.org/s/391520/
  - "Wine Glass Ringing/Singing", BJCurlee, https://freesound.org/s/396293/
  - "Metal Footsteps", SoftDistortionFX, https://freesound.org/s/398937/
  - "Door Open Close Heavy Wooden Medium Creak Seal Theatre", LampEight, https://freesound.org/s/402464/
  - "Door Open Close Heavy Wooden Hard Loud Creak Seal Theatre", LampEight, https://freesound.org/s/402465/
  - "Katana sword.wav", crawfordjohnb@bellsouth.net, https://freesound.org/s/403235/
  - "Metal Door.mp3", Yin_Yang_Jake007, https://freesound.org/s/411884/
  - "short pigeon wing flap", zouzmusic, https://freesound.org/s/414671/
  - "Summer afternoon Meadow ATM birds and crickets.wav", DanGasior, https://freesound.org/s/414907/
  - "Swinging staff whoosh (strong) 04.wav", Nightflame, https://freesound.org/s/422513/
  - "Water_Spashing_One_Shot.wav", IPaddeh, https://freesound.org/s/422872/
  - "The Knights Hall IR.wav", johnnyguitar01, https://freesound.org/s/423712/
  - "Short Whoosh, 13x", Kinoton, https://freesound.org/s/427979/
  - "Rustling leaves", giddster, https://freesound.org/s/437356/
  - "G26-12a-Wood Splinters.wav", craigsmith, https://freesound.org/s/438331/
  - "Fish Splashing Pond.wav", kylecutsfilms, https://freesound.org/s/443380/
  - "Singing Bowl singing", steffcaffrey, https://freesound.org/s/449950/
  - "campground wood outhouse haunting airy ambience in shit receptacle part1 hollow wind drone.flac", kyles, https://freesound.org/s/451130/
  - "branch breaking forest twig snap crunch.wav", kyles, https://freesound.org/s/452570/
  - "metal crank groan.flac", kyles, https://freesound.org/s/453333/
  - "wind steady distant forest roar air tone active.flac", kyles, https://freesound.org/s/454367/
  - "door wood old slow creaks open close or ship hull list2.flac", kyles, https://freesound.org/s/455757/
  - "wood door old open close slow creak steps enter.flac", kyles, https://freesound.org/s/455852/
  - "Footsteps on hollow wood", florianreichelt, https://freesound.org/s/459970/
  - "Water Drip", spanrucker, https://freesound.org/s/466559/
  - "Wind over chimney (closed stove)", richwise, https://freesound.org/s/482288/
  - "R27-47-Drawbridge Opens.wav", craigsmith, https://freesound.org/s/483228/
  - "Footsteps_Mud_03.wav", BenDrain, https://freesound.org/s/487875/
  - "Footsteps_Mud_02.wav", BenDrain, https://freesound.org/s/488069/
  - "15. Frog jumping into water.wav", 16G_Panska_Sand_Nikolas, https://freesound.org/s/499004/
  - "CrowOrRaven2.wav", iwanPlays, https://freesound.org/s/512780/
  - "CrowOrRaven1.wav", iwanPlays, https://freesound.org/s/512781/
  - "impact-stone-heavy.wav", kasparsj, https://freesound.org/s/513694/
  - "Oil Lantern Open and Close", ImAFoley, https://freesound.org/s/516740/
  - "pouring sand and salt 2.mp3", mariethompson, https://freesound.org/s/516920/
  - "Water Drip 7", magnuswaker, https://freesound.org/s/524221/
  - "Knife throw wood hits", shtran, https://freesound.org/s/531877/
  - "Leather impacts .wav", 200221-WeanBekker, https://freesound.org/s/543698/
  - "machete on wood cabinet metal clank clunk.wav", rsellick, https://freesound.org/s/545548/
  - "Sword drawn", colorsCrimsonTears, https://freesound.org/s/545695/
  - "FXSaSc Wood Tree Trunk Impact Ground Forest 5 Variants", Profispiesser, https://freesound.org/s/550918/
  - "Foley_Impact_Stones_Strong_Debris_Stereo_DS.wav", Nox_Sound, https://freesound.org/s/554148/
  - "owl_hooting_000102_0145S3 002-070 000-002 068-074.wav", Gerent, https://freesound.org/s/558396/
  - "owl_hooting_000102_0145S3 002-070 000-002 007-015.wav", Gerent, https://freesound.org/s/558398/
  - "sword against sword.wav", Fenodyrie, https://freesound.org/s/568790/
  - "200906 Water waves lapping, lake, gentle, close, PEC 9am.flac", TRP, https://freesound.org/s/568819/
  - "Birds at dawn.wav", AntonioZozobra, https://freesound.org/s/579834/
  - "Wood Pigeon Call", D4XX, https://freesound.org/s/607224/
  - "waterfall roars and birds chirp", PostProdDog, https://freesound.org/s/607821/
  - "Blacksmith.wav", LarsErikErtzgaardRingen, https://freesound.org/s/609757/
  - "121003 Pigeon flock fly away, wing flaps, Toronto.wav", TRP, https://freesound.org/s/616623/
  - "2022-02-06 wood creak 4.wav", sit_walk, https://freesound.org/s/618082/
  - "2022-02-06 wood creak 1.wav", sit_walk, https://freesound.org/s/618085/
  - "crowd int show movement walla murmur active whispers no steps nice smooth detailed sweetener.flac", kyles, https://freesound.org/s/637466/
  - "swoosh.wav", FuSioN408, https://freesound.org/s/641741/
  - "Tawny Owl", faxfaxfax, https://freesound.org/s/655380/
  - "winch and metallic chain.wav", vestibule-door, https://freesound.org/s/669695/
  - "Machete cuts a branch in the forest, foliage shaking, knife blade and traffic hum", felix.blume, https://freesound.org/s/672030/
  - "Meadow prairie atmosphere at dusk with frogs, cricket, quiet atmosphere, distant water flow, river, in Amazon rainforest", felix.blume, https://freesound.org/s/672327/
  - "spring brook in beech tree forest.wav", anskun, https://freesound.org/s/680652/
  - "Walking footsteps on wood.WAV", thomasanthony321, https://freesound.org/s/682774/
  - "Knocking on the beacon", itinerantmonk108, https://freesound.org/s/700573/
  - "Fabric Flapping", IENBA, https://freesound.org/s/701647/
  - "Chopping a tree trunk with an Axe. OWI.wav", JesterWhoo, https://freesound.org/s/706978/
  - "Footsteps Slate", LewisEmmott5, https://freesound.org/s/732572/
  - "chains_whipAndTighten", C_Sander, https://freesound.org/s/733608/
  - "Leather - Fraternal pats, brotherhood", Vrymaa, https://freesound.org/s/734550/
  - "Body - Fall, heavy dangerous", Vrymaa, https://freesound.org/s/734629/
  - "Parchment - Unroll", Vrymaa, https://freesound.org/s/753282/
  - "Axe chopping wood", xkeril, https://freesound.org/s/753925/
  - "WGSH_Whoosh_ODIMog_OWISFX", OMogadime, https://freesound.org/s/766759/
  - "WOODBrk_Twig Snap_ODIMog_OWISFX", OMogadime, https://freesound.org/s/766760/
  - "Footsteps Moss - Forest, walk, jog & run", Vrymaa, https://freesound.org/s/770095/
  - "wood_tear", loganzsound, https://freesound.org/s/774268/
  - "IR_In The Forest.Distance 40m.Front 1_EM", newlocknew, https://freesound.org/s/779206/
  - "Metal Grate Running", Oilcan03, https://freesound.org/s/786977/
  - "tree_creak_1", Comradar, https://freesound.org/s/797991/
  - "tree_creak_2", Comradar, https://freesound.org/s/797992/
  - "tree_creak_3", Comradar, https://freesound.org/s/797993/
  - "tree_creak_4", Comradar, https://freesound.org/s/797994/
  - "tree_creak_5", Comradar, https://freesound.org/s/797995/
  - "WATRMvmt_Outdoor, Small River, Wading Through water, Distant Traffic Hum, Recording 1, Tascam DR-05X, Mono, 48Khs, 24 bit_JW Audio", JW_Audio, https://freesound.org/s/803665/
  - "Harness Armour straps - Baldric or military equipment", Vrymaa, https://freesound.org/s/805470/
  - "WINDVege_Macclesfield Forest, Morning, Medium Wind, Trees, Recording 4_JW Audio", JW_Audio, https://freesound.org/s/819351/
  - "BIRDSong_Macclesfield Forest, Morning, Wren, Siskan, Chiffchaff, Blackcap, Robin, Coal Tit, Great Tit, Recording 7_JW Audio", JW_Audio, https://freesound.org/s/819352/
  - "old elevator door", _sinny_, https://freesound.org/s/822412/
  - "20250906- night Gergueil - D104 Combe du milieu H1n Best-of", Sadiquecat, https://freesound.org/s/825821/
  - "Movement of heavy fabric being thrown about", Wigglesworth, https://freesound.org/s/830150/
  - "Industrial Lever", Autobot8299, https://freesound.org/s/835550/
  - "wade", Robo9418, https://freesound.org/s/841834/
  - "Low Stone Rubbing – Deep Rock Scrape", NikoletB, https://freesound.org/s/846434/
  - "wade", coffeemakessounds, https://freesound.org/s/849638/
  - "Footsteps on the Dirt", Ismode, https://freesound.org/s/853198/
  - "A body falling to the ground, with leaf crush", Wigglesworth, https://freesound.org/s/853591/
  - "Vegetation, grass, moss, foliage, handling, rustling, bushes, light_footsteps", Oldome, https://freesound.org/s/853612/
  - "medieval bellows", Artiom_Constantinov, https://freesound.org/s/856539/
  - "IR balloon under-mic - Art exhibit courtyard chimney - (NT5o)", Sadiquecat, https://freesound.org/s/862006/
  - "Hand thumps on wall", lreeve, https://freesound.org/s/862895/
  - "Flag Rustle 2, Foley, Med Distance", CHallSmith, https://freesound.org/s/870602/
  - "Weird Sheet Rustle", CHallSmith, https://freesound.org/s/870603/
  - "Whooshes", IENBA, https://freesound.org/s/875462/
  - "Sandhill Crane", National Park Service (Yellowstone sound library, NPS), https://www.nps.gov/nps-audiovideo/legacy/mp3/imr/avElement/yell-YELLFLBCSACR20075171.mp3. The library says: "The files available here were recorded in the park and are in the public domain. They may be downloaded and used without limitation; however, please credit the "National Park Service" where appropriate." (read on 2026-12-31)
  - "Grizzly Bear Vocalizations", National Park Service (Yellowstone sound library, NPS), https://www.nps.gov/nps-audiovideo/legacy/mp3/imr/avElement/yell-YELLGrizzlyBearVocalizations20160520Android1.mp3. The library says: "The files available here were recorded in the park and are in the public domain. They may be downloaded and used without limitation; however, please credit the "National Park Service" where appropriate." (read on 2026-12-31)
  - "Grizzly Bear C", National Park Service (Yellowstone sound library, NPS), https://www.nps.gov/nps-audiovideo/legacy/mp3/imr/avElement/yell-YELLgrizzlyC20160626SM303143.mp3. The library says: "The files available here were recorded in the park and are in the public domain. They may be downloaded and used without limitation; however, please credit the "National Park Service" where appropriate." (read on 2026-12-31)
  - "Fountain Paint Pot", National Park Service (Yellowstone sound library, NPS), https://www.nps.gov/nps-audiovideo/legacy/mp3/imr/avElement/yell-FountainPaintPot.mp3. The library says: "The files available here were recorded in the park and are in the public domain. They may be downloaded and used without limitation; however, please credit the "National Park Service" where appropriate." (read on 2026-12-31)
  - "Dragon's Mouth Spring", National Park Service (Yellowstone sound library, NPS), https://www.nps.gov/nps-audiovideo/legacy/mp3/imr/avElement/yell-DragonsMouth.mp3. The library says: "The files available here were recorded in the park and are in the public domain. They may be downloaded and used without limitation; however, please credit the "National Park Service" where appropriate." (read on 2026-12-31)
  - "Bison", National Park Service (Yellowstone sound library, NPS), https://www.nps.gov/nps-audiovideo/legacy/mp3/imr/avElement/yell-YELLMM8K2005918Bison.mp3. The library says: "The files available here were recorded in the park and are in the public domain. They may be downloaded and used without limitation; however, please credit the "National Park Service" where appropriate." (read on 2026-12-31)
  - "Elk Bull and Cows", National Park Service (Yellowstone sound library, NPS), https://www.nps.gov/nps-audiovideo/legacy/mp3/imr/avElement/yell-YELLElkBullandCows20151018T012.mp3. The library says: "The files available here were recorded in the park and are in the public domain. They may be downloaded and used without limitation; however, please credit the "National Park Service" where appropriate." (read on 2026-12-31)
  - "Common Loon", National Park Service (Yellowstone sound library, NPS), https://www.nps.gov/nps-audiovideo/legacy/mp3/imr/avElement/yell-YELLCOLO20160913T18ms.mp3. The library says: "The files available here were recorded in the park and are in the public domain. They may be downloaded and used without limitation; however, please credit the "National Park Service" where appropriate." (read on 2026-12-31)

## Interface
- Icons: game-icons.net set (npm `@iconify-json/game-icons`), CC BY 3.0, by Lorc, Delapouite and contributors. Recoloured. Credit is shown in the game's settings. Picked by `tools/build-icons.mjs`
- Lettering: Alegreya Sans and Alegreya SC by Juan Pablo del Peral, SIL Open Font License 1.1 (npm `@fontsource`)
- Portraits: painted by the game from its own models
- Pictures of items (`public/assets/items`): taken from our own models by `tools/build-item-pictures.mjs`; materials, trinkets and the purse are small models of our own in `tools/item-pictures.html`, some with the Poly Haven CC0 bark, moss, root and bone surfaces listed here
- The three bottles of The Green Bottle (`public/assets/items/brew-*.webp`): our own, computed by `tools/build-bottle-pictures.mjs`
- Leather, linen, strap, loop and tab of the roll (`public/assets/ui/roll/*.webp`): our own, computed from height fields and lit by one light; the grain comes from the leather and cloth textures already listed here
- Frames, gems and platform (`public/assets/ui`): our own, computed by `tools/art/`
- The hand in which notes are written: Fondamento Italic (Astigmatic), SIL Open Font License 1.1 (npm `@fontsource`), in `src/ui/fonts`
- Lettering of headings: Grenze Gotisch (Omnibus-Type), SIL Open Font License 1.1 (npm `@fontsource`), in `src/ui/fonts`
- Icons `grave`, `mirror`, `reap`, `wardwake` and `abilities`: our own drawings
- The Bladesworn's seven swords: our own shapes, built in `src/world/swords.js`

The Windows launcher runs on Electron 45.8.3 (MIT), with Chromium and FFmpeg inside it; their licences travel in its folder. Its title picture is a view of our own city. Its icon is the dandelion from game-icons.net (CC BY 3.0), recoloured.

- Walking and running (`gait.bin`): Carnegie Mellon University Graphics Lab Motion Capture Database, clips 16_15, 16_21, 07_12, 35_18 and 16_45, in the BVH conversion by Bruce Hahne (https://github.com/una-dinosauria/cmu-mocap), fitted to our skeleton by `tools/build-gait.py`. The database says: "Use this data! This data is free for use in research and commercial projects worldwide." The conversion says: "CMU places no restrictions on the use of the original dataset, and I (Bruce) place no additional restrictions on the use of this particular BVH conversion." Credit they ask for: "The data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217."
- Turning, stopping and starting (`strides.bin`): the same Carnegie Mellon database and conversion, clips 127_05 and 127_17, fitted to our skeleton by `tools/build-strides.py`.
- The first two light blows of each Calling (`gait.bin`, clips `Cut_`): the same Carnegie Mellon database and conversion, clip 02_07 (swordplay), fitted to our skeleton by `tools/build-cuts.py`. Steps, the shield arm, the left hand on the long grip and the way into and out of the guards are our own.
- How arms and back stand in the blows of the Bladesworn (`gait.bin`, clips `Blade_`): "Dataset for Touché: Data-Driven Interactive Sword Fighting in Virtual Reality" by Javier Dehesa, Andrew Vidler, Christof Lutteroth and Julian Padget, University of Bath Research Data Archive, 2020, https://doi.org/10.15125/BATH-00754 (https://researchdata.bath.ac.uk/754), CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/), adapted to our skeleton by `tools/build-blows.py`. Steps, lines and timing of the blows are our own.

- Sharpening method: AMD FidelityFX RCAS (MIT), rewritten in `src/world/sharpen.js`. Loading pictures: shots of the game itself.

## Music
All CC0, each page or licence file checked on 2026-12-31. The tune is our own.
- Guitar: "GuitarDandCWithLONGERFade", played by Kevin Boucher (kvgarlic; asks to be named), https://freesound.org/s/209334/
- Kantele: "5-string kantele soundscape+ fx 2", Aanimaisema-tiimi, https://freesound.org/s/725729/
- Celli and violas: single recorded notes from "VSCO 2 Community Edition", Versilian Studios, https://github.com/sgossner/VSCO-2-CE
- Corrow's music (`public/assets/music/corrow-ground.mp3` and `corrow-song.mp3`, in the game; made by `tools/music/corrow.py`, the tune is our own): the guitar and the kantele above, and single recorded notes of viola, cello and clarinet from the same VSCO 2 Community Edition
- Elder Stag's music (`public/assets/music`, in the game; made by `tools/music/stag.py`) and the bell of Reedmere with its answer (a sample, not in the game yet): double bass, celli, violas, horn, trombone, tuba, kettledrums, bass drum, a large skin drum, slit drums and gong, all single recorded notes from the same VSCO 2 Community Edition
- Men's voices there: "Voice Choir OOOH.wav", Uzbazur, https://freesound.org/s/413713/ and "Tibetan monks.wav", nemaavla, https://freesound.org/s/344683/ (preview quality)
- The bell there: "Church Clock Strikes 3.wav", JarredGibb, https://freesound.org/s/219050/, its clapper from "Blacksmith.wav", see Sounds
- The tones of choosing, beginning and rising (`public/assets/air/rise.mp3`, in the game; made by `tools/music/rise.py`): double bass, celli, violas, horn and bass drum from VSCO 2 Community Edition, the voice of Uzbazur (as above), and cloth, iron, blade and thud from our own `sounds.mp3`

- Fallen rock in Corrow's hole (`public/assets/city/scree.json`): the shapes only of boulder_01, rock_moss_set_01 and rock_moss_set_02, Poly Haven, CC0 (https://polyhaven.com/a/ and the name). Prepared by `tools/build-scree.mjs`. The bark of the great roots there is tree_bark_03, see The Underwood
- Cut faces of the quarry in Corrow (`public/assets/city/quarry_diff.webp`, `quarry_nor.webp`): marble_cliff_04, Poly Haven, CC0, https://polyhaven.com/a/marble_cliff_04
- Hollows, roughness and height packed into one picture each (`public/assets/city/quarry_orh.webp` from marble_cliff_04, `slate_orh.webp` from roof_slates_03, `flags_orh.webp` from monastery_stone_floor): Poly Haven, CC0, https://polyhaven.com/a/marble_cliff_04, https://polyhaven.com/a/roof_slates_03, https://polyhaven.com/a/monastery_stone_floor
- Trees of Corrow seen from afar (`public/assets/city/far-trees.webp`): pictures of trees the game already has, the scanned fir (fir_sapling_medium, Poly Haven, CC0) and trees grown by EZ-Tree (MIT) with its oak and ash sprigs. Drawn by `tools/bake-far-trees.mjs`
- The same trees from eight sides with the way they face (`public/assets/city/far-round.webp`, `far-round-n.webp`): drawn from the same sources by `tools/bake-far-trees-round.mjs`. Keeping their cover in small versions follows I. Castano's article "Computing Alpha Mipmaps"; the code is our own.
- The ground of the hills round Corrow (`public/assets/city/far-land_diff.webp`): painted by `tools/bake-far-land.mjs`, no outside source.

## The Underwood
- Bark, ground and rock: japanese_cedar_bark, tree_bark_03, forest_ground_04, mossy_rock, Poly Haven, CC0 (https://polyhaven.com/a/ and the name)
- Trees, roots, cottage, camp: made in code (`src/world/underwood/`)
- The showcase grove (`public/assets/grove/`): boulder_01, rock_moss_set_01, dead_tree_trunk_02, tree_stump_01, shrub_sorrel_01, celandine_01, Poly Haven, CC0 (https://polyhaven.com/a/ and the name). Prepared by `tools/build-grove.mjs`. The gate, its walls, the trees and the tall ferns: made in code (`src/world/showcase/`)
- Creatures of the Underwood, and the wings of the Veilmoth (`veilmoth_wing.webp`, `veilmoth_mask.webp`): sculpted and painted in code (`tools/beasts.py`)
- Barkhound, Reacher, Lampwick, the Hollow Hart: our own, sculpted by `tools/beasts.py` and packed by `tools/build-beasts.mjs`. All movement is made in code
- The horse with its saddle and bridle (`public/assets/wood/horse.glb`): our own, sculpted by `tools/horse.py` and packed by `tools/build-beasts.mjs`. Its short hair (`shorthair.webp`): drawn by `tools/build-shorthair.py`. All movement is made in code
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
  - Danjocross, https://freesound.org/s/546237/
  - georgesavic, https://freesound.org/s/593472/
  - Magnesus, https://freesound.org/s/729440/

## Code
- `src/world/taau.js`: three.js's TAAUNode (MIT, Copyright three.js authors), changed in one place
- `launcher/art` and `launcher/forged.woff2`: copies of the game's own interface art (made with `tools/art`) and of Grenze Gotisch (SIL OFL 1.1).

## The Menders of Ambrell
All CC0. Painted together into one picture by `tools/paint-menders.py`; the shapes are our own (`tools/menders.py`).
- Cloth, hide and bark: denim_fabric_03, rough_linen, hessian_230, poly_wool_herringbone, fabric_leather_02, bark_brown_02, Poly Haven (polyhaven.com)
- Mask and cut ends of logs: TreeEnd002 and TreeEnd005, ambientCG (ambientcg.com)

## The lake and the shared kit (`public/assets/lake`, `src/world/kit`)
From the owner's own Underwood reference; its `CREDITS.md` and `EZ-TREE-LICENSE.txt` lie beside the files.
- Code for trunks, roots, ferns, grass, fog, light and finish: Underwood reference, ported. Small trees: EZ-Tree by Daniel Greenheck (MIT), `src/world/kit/ez-tree.js`
- bark001, bark002, bark014: ambientCG Bark001, 002, 014 (CC0), by way of EZ-Tree; color and normal again at twice the size, and occlusion, roughness and height packed into bark*_ORH.jpg (red, green, blue), from ambientcg.com itself
- oak, ash, aspen sprigs, grass, dirt, white and blue flower: EZ-Tree (MIT)
- dry_leaves: ambientCG LeafSet030 (CC0), color and opacity joined in one picture
- forest_leaves_02, forest_leaves_04, rock_boulder_dry: Poly Haven (CC0)
- Dead wood of the forest kit (`public/assets/kit/`): dead_tree_trunk, dead_tree_trunk_02, tree_stump_01, Poly Haven, CC0 (https://polyhaven.com/a/ and the name). Prepared by `tools/build-deadwood.mjs`.
- Old boards of the kit (`public/assets/kit/old_planks.webp`): old_planks_02, Poly Haven, CC0 (https://polyhaven.com/a/old_planks_02), 1k, as webp.
- Fir boughs of the forest (`public/assets/lake/fir.webp`): laid together by `tools/fir-bough.py` from the 2k twig pictures (colour and mask) of the scanned fir (fir_sapling_medium, Poly Haven, CC0, https://polyhaven.com/a/fir_sapling_medium), which the city already uses. One spray fills the whole picture.

Pictures of items: drawn by the game itself from its own models (`src/world/icons`), kept on each computer. Made in code for them alone, our own work: everything in `src/world/icons/things.js`, among it the strip of old hide, the iron rivets and the Stumpback Shell.

Tables of the shops (`public/assets/ui/table/`): made by `tools/build-tables.py` from surfaces that are already in the game and listed above (ui/steel, city/wood_diff, kit/old_planks, leather_diff, lake/bark001, wood/root_diff, wood/moss_diff, wood/trunk_diff). The weave of linen and silk is computed, our own work.
