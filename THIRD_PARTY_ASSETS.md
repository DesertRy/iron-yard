# Modellek, hangok és alkotók

## Medálok és bemondó

Az angol bemondó eredeti hangját **VoiceBosch** vette fel és készítette a [WARLORD – Announcer Audio Pack](https://voicebosch.itch.io/warlord-announcer-audio-pack) részeként. A felhasznált felvételek a Rampage, Triple Kill, Dominating, Unstoppable, Headshot és Annihilation. Az eredeti felvételek az `art_source/announcer` mappában találhatók.

Az eredeti felvételek és a belőlük készített hat bemondás az [Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/) licenc alatt érhetők el. Az Iron Yard változataiban megvágtuk a csendet, monóra kevertük, mélyítettük, hangszínszabályoztuk és rövid visszhanggal láttuk el a hangot. A módosított bemondások az `assets/audio/medals` mappában vannak. Terjesztéskor őrizd meg a szerzőmegjelölést, a forrás, a változtatások és a licenc adatait.

Az `art_source/build_awards.py` Python és NumPy segítségével készíti a bemondások játékbeli változatait és a három saját, szintetizált jutalomhangot (`medal_0.wav`, `medal_1.wav`, `medal_2.wav`). Az `assets/ui/medals.png` hat jelvénye a játékhoz készült az OpenAI képgenerátorával.

## 357 Python Revolver (Rigged/Game Ready)

- Alkotó: **Erai / InfuriatingScholar**.
- Forrás: https://sketchfab.com/3d-models/357-python-revolver-riggedgame-ready-3b81c991e9c84236a5c03895f9ca0aa3
- Licenc: **Creative Commons Attribution 4.0 International**, https://creativecommons.org/licenses/by/4.0/
- A felhasználó által letöltött eredeti FBX és a hozzá tartozó textúrák felhasználásával.
- Átdolgozások: mértékegység és tengelyek egységesítése; az eredeti merev csontcsoportok külön mozgatható Godot-alkatrészekké alakítása; PBR-anyagok újrakötése az eredeti szín-, normál-, érdesség- és fémességtérképekkel; játékbeli lövés- és újratöltés-mozgás.

## Csupasz kéz és alkar

A [MakeHuman hm08 modellje és súlyozása](https://github.com/makehumancommunity/makehuman/tree/master/makehuman/data) és a [MakeHuman rendszerassetek](https://static.makehumancommunity.org/assets/assetpacks/) `middleage_lightskinned_male_diffuse.png` textúrája a [MakeHuman CC0 licencével](https://static.makehumancommunity.org/about/license.html) érhető el. Az `art_source/hands` tartalmazza a bemeneti fájlokat.

Az `art_source/build_hands.py` leválasztja a jobb kéz és alkar felületét, tükrözi a másik oldalhoz, és mindkét oldalt az Arms6 csontvázára illeszti. Az export csak a kéz és az alkar textúrarészleteit használja. A játékbeli bőr anyagát a `scripts/hand_skin.gdshader` adja.

## Arms6

A pillangókéshez az Arms6 csontváza új ujj- és csuklópózokat kapott a `scripts/butterfly.gd` fájlban. A kés modelljét és támadáshangjait az `art_source/build_butterfly.py` állítja elő. A revolver és a pillangókés elővételéhez és pörgetéséhez az `art_source/weapon_foley.py` kever saját sztereó hangokat az alább felsorolt CC0 felvételekből (AugustSandberg, Anthousai, xkeril, Michael Klier), szintetizált fémrezgésekkel és suhanásokkal.

- Alkotó: **DJMaesen / bumstrum**.
- Forrás: https://sketchfab.com/3d-models/arms6-bf049910accc4d71838a5a5272aedfef
- Licenc: **Creative Commons Attribution 4.0 International**, https://creativecommons.org/licenses/by/4.0/
- A felhasználó által letöltött eredeti FBX és az eredeti 4096 × 4096 képpontos szín-, normál- és érdességtérképek felhasználásával.
- Átdolgozások: bal/jobb kar szétválasztása, egységes méret és irány, ujjcsontokkal kialakított revolverfogás új nyugalmi pózként, eredeti UV-k és bőrsúlyok megőrzése, legfeljebb négy normalizált csontsúly csúcsonként, külön mozgatható támasztó kéz; ravaszhúzás és újratöltés közbeni ujjmozgás.

Az alkotók nem támogatói vagy jóváhagyói a projektnek. A licencmegjelölés és a változtatások jelzése az assetekkel együtt terjesztendő.

## Szerkeszthető összetett forrás

A kesztyűs alapot (`art_source/python_arms6_fitted.blend`) az `art_source/assemble_downloaded_viewmodel.py` állítja elő. A csupasz kezes változat az `art_source/python_hands.blend` fájlban szerkeszthető. A játék az `assets/viewmodel/python_hands.glb` exportot használja.

Az előző, saját készítésű geometriai prototípus megmaradt összehasonlításhoz, de a játék már a fenti, külső alkotóktól származó modelleket használja.

## Rook, a fegyverkereskedő

Az alapmodell a Mint által generált [Lumberjack](https://mint.gg/free-3d-models/lumberjack), [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Az eredeti modell statikus. A játékban a pulthoz igazított felsőtest szerepel, a fejsze nélkül. A szürke szakáll, a szemüveg, a tölténytartó, a névtábla, a csontváz és a három animáció a játékhoz készült.

A Blender-forrás az `art_source/rook/rook.blend`, az újraépítő szkript az `art_source/rook/build_rook.py`. A játék az `assets/npc/rook.glb` fájlt használja a `scripts/rook.gdshader` anyaggal.

## Katonamodell és animációk

Az `assets/enemies/guard.glb` a következő ingyenes források átdolgozásával készült. A [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) alatt közzétett elemekkel együtt terjeszd ezt a szerzőmegjelölést és az átdolgozások leírását.

- DanlyVostok (1799danly) – [Military tactical suit (LowPolyGameReady)](https://sketchfab.com/3d-models/military-tactical-suit-lowpolygameready-ef698ce36b1545a78ce592dd3db4c7ed), CC BY 4.0. A katonák ruhája, testmodellje, felszerelése, csontváza és textúrái.
- BAMEN – [FREE Military Soldier RIGGED](https://sketchfab.com/3d-models/free-military-soldier-rigged-e9c56308a67d4a3db62e914fafa4d198), CC BY 4.0. Az animációk köztes csontváza.
- Ian Mason, Sebastian Starke és Taku Komura – [100STYLE](https://zenodo.org/records/8127870), CC BY 4.0. A futás alsótestének mozgásrögzítésből származó ciklusa.
- Quaternius – [Universal Animation Library](https://quaternius.com/packs/universalanimationlibrary.html) 1 és 2 Standard, [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Alaphelyzet, futás, közelharc, találat és elesés.
- A két forrásfájl az [IRONLINE projekt](https://github.com/cktang88/3d-fps) nyilvános [karakterkönyvtárából](https://github.com/cktang88/3d-fps/tree/main/public/assets/models/characters) származik. A projekt közreműködői a `soldier_tac.glb` textúráit WebP-re alakították, a `soldier.glb` fájlban a klipeket közös csontvázra vitték át, és a mozgásrögzítésből ismételhető ciklusokat készítettek. Az eredeti szerzőmegjelölések a [projekt leírásában](https://raw.githubusercontent.com/cktang88/3d-fps/main/README.md) szerepelnek.

Az Iron Yard saját átdolgozását az `art_source/yard/build_soldier.py` végzi. Egységesíti a léptéket és a csontok tájolását, a taktikai ruhás modellre viszi át az öt klipet, összeilleszti a futómozgásokat, igazítja a fejhallgatót, a tekintetet, a kéztartást és a bakancsok talajérintését. A játékban a közelharc és az elesés sebessége is változik.

A futó és a páncélos az eredeti taktikai ruha egyes elemeit átszínezve, eltérő arányokkal használja. A fejvédők, a heveder, a sál és a páncélelemek saját Blender-modellek. Az `art_source/yard/build_gear.py` készíti őket, a `scripts/enemy_gear.gd` az animált csontokhoz rögzíti őket.

Az `assets/enemies/krait.glb` a fenti katonamodell csontvázát, maszkját, szemét, bakancsát és egyes animációit használja. Az `art_source/yard/build_krait.py` Blenderben készíti a harcos testét, vörös-arany felszerelését, kesztyűit, fejpántját és az egyedi harci mozdulatokat. Az alapállás, a tisztelgés, a roham előtti felkészülés, a térdcsapás és az ütéskombó ehhez a karakterhez készült. A belépő, a gong és a roham hangjait az `art_source/build_ring.py` szintetizálja.

## Gyárudvar

Az `assets/yard` mappa anyagai a [Poly Haven CC0-licencével](https://polyhaven.com/license) érhetők el.

- Burkolat és falak – [Concrete Floor Damaged 01](https://polyhaven.com/a/concrete_floor_damaged_01), [Worn Asphalt](https://polyhaven.com/a/worn_asphalt), [Concrete Wall 004](https://polyhaven.com/a/concrete_wall_004), [Factory Brick](https://polyhaven.com/a/factory_brick).
- Fémfelületek – [Rusty Painted Metal](https://polyhaven.com/a/rusty_painted_metal), [Rusty Metal Shutter](https://polyhaven.com/a/rusty_metal_shutter), [Rusty Corrugated Iron](https://polyhaven.com/a/rusty_corrugated_iron).
- Felhőpanoráma – [Kloofendal 38d Partly Cloudy (Pure Sky)](https://polyhaven.com/a/kloofendal_38d_partly_cloudy_puresky). A játék a színeit és a fényességét az éjszakai jelenethez igazítja.

## Háttérzene

MintoDog – [Heavy Battle 1](https://opengameart.org/content/heavy-battle-1), [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Az eredeti sztereó Ogg Vorbis-felvétel az `assets/music/heavy_battle_1.ogg` fájlban található. Az ismétlést és a hangerőváltásokat a játék vezérli.

## Hangfelvételek

Az alábbi Freesound-felvételek mindegyikét [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) megjelöléssel tették közzé. Az `art_source/audio` mappában a nyilvános, jobb minőségű MP3-előnézetek találhatók a Freesound-azonosítójuk szerint. Az `art_source/mix_audio.py` a felvételeket vágja, szűri, áthangolja, egymásra rétegzi, majd 44,1 kHz-es, 16 bites WAV-fájlokba menti.

| Felhasználás | Alkotó és forrás |
| --- | --- |
| Revolverlövés és sztereó visszaverődések | Jon285 – [357Mag.wav](https://freesound.org/people/Jon285/sounds/49512/) és Shark_Anthony – [357 Magnum Revolver Gunshot with Tail](https://freesound.org/people/Shark_Anthony/sounds/683175/) |
| Fémes szerkezeti hangok, üres elsütés, találat | AugustSandberg – [Revolver Reload](https://freesound.org/people/AugustSandberg/sounds/508744/) |
| Betonra hulló hüvelyek | Anthousai – [bullet shells – handfull](https://freesound.org/people/Anthousai/sounds/337236/) |
| Lépések, megállás és talajfogás | ralph.whitehead – [Footsteps Running On Concrete Floor Fast Pace](https://freesound.org/people/ralph.whitehead/sounds/565708/) és sturmankin – [concrete_17c_boots_run](https://freesound.org/people/sturmankin/sounds/272301/) |
| Ruhazaj, felszerelés, csúszás | xkeril – [Clothes movements](https://freesound.org/people/xkeril/sounds/788342/) és Michael Klier – [Bundeswehr Bag](https://freesound.org/people/Michael%20Klier/sounds/264653/) |
| Becsapódás és sérülés | MuteLoops – [Damp Sock Body Hits](https://freesound.org/people/MuteLoops/sounds/520943/) és insanity54 – [body_hit](https://freesound.org/people/insanity54/sounds/276600/) |
| Játékos és ellenfél fájdalomhangjai | MrFossy – Voice Adult Male Pain Grunts [01](https://freesound.org/people/MrFossy/sounds/547203/), [07](https://freesound.org/people/MrFossy/sounds/547205/), [12](https://freesound.org/people/MrFossy/sounds/547195/), [13](https://freesound.org/people/MrFossy/sounds/547192/), [17](https://freesound.org/people/MrFossy/sounds/547196/) és [18](https://freesound.org/people/MrFossy/sounds/547197/) |
