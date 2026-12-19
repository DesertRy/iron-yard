# Asset credits and licenses

## Medals and announcer

**VoiceBosch** recorded and produced the [WARLORD – Announcer Audio Pack](https://voicebosch.itch.io/warlord-announcer-audio-pack). Iron Yard uses Rampage, Triple Kill, Dominating, Unstoppable, Headshot and Annihilation. The original recordings are in `art_source/announcer`.

The originals and the six adapted calls are available under [Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). The game versions in `assets/audio/medals` trim silence, mix to mono, lower the pitch, adjust the equalization and add a short echo. Keep the attribution, source, changes and license information with the recordings when redistributing them.

`art_source/build_awards.py` uses Python and NumPy to process the calls and synthesize three reward sounds (`medal_0.wav`, `medal_1.wav` and `medal_2.wav`). The six badges in `assets/ui/medals.png` were created for Iron Yard with OpenAI’s image generator.

## 357 Python Revolver (Rigged/Game Ready)

[357 Python Revolver](https://sketchfab.com/3d-models/357-python-revolver-riggedgame-ready-3b81c991e9c84236a5c03895f9ca0aa3) by **Erai / InfuriatingScholar**, [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).

The adaptation uses the original FBX and textures. It standardizes units and axes, converts rigid bone groups into independently moving Godot parts and reconnects the original color, normal, roughness and metallic maps to PBR materials. The firing and reload motions were made for the game.

## Bare hands and forearms

The [MakeHuman hm08 mesh and weights](https://github.com/makehumancommunity/makehuman/tree/master/makehuman/data) and `middleage_lightskinned_male_diffuse.png` from the [MakeHuman system assets](https://static.makehumancommunity.org/assets/assetpacks/) are available under [MakeHuman’s CC0 license](https://static.makehumancommunity.org/about/license.html). The source files are in `art_source/hands`.

`art_source/build_hands.py` isolates the right hand and forearm, mirrors the mesh for the left side and fits both to the Arms6 skeleton. The export only uses the hand and forearm regions of the texture. `scripts/hand_skin.gdshader` renders the skin.

## Arms6

[Arms6](https://sketchfab.com/3d-models/arms6-bf049910accc4d71838a5a5272aedfef) by **DJMaesen / bumstrum**, [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).

The original FBX includes 4096 × 4096 color, normal and roughness maps. The adaptation separates the arms, standardizes scale and orientation, and sets a revolver grip as the rest pose. It preserves the original UVs and skin weights with up to four normalized bone weights per vertex. The support hand moves independently, and fingers animate during trigger pulls and reloads.

`scripts/butterfly.gd` adds wrist and finger poses to the Arms6 skeleton. `art_source/build_butterfly.py` generates the butterfly knife and its attack sounds. `art_source/weapon_foley.py` mixes stereo draw and spin sounds for both weapons from the CC0 recordings by AugustSandberg, Anthousai, xkeril and Michael Klier listed below, adding synthesized metal resonances and swishes.

The creators do not endorse this project. Include the attribution, licenses and modification notes when distributing these assets.

## Editable first-person models

`art_source/assemble_downloaded_viewmodel.py` builds the gloved base in `art_source/python_arms6_fitted.blend`. Edit the bare hands in `art_source/python_hands.blend`. The game loads `assets/viewmodel/python_hands.glb`. The original geometric prototype is available for comparison.

## Rook, the arms dealer

Rook uses Mint’s static [Lumberjack](https://mint.gg/free-3d-models/lumberjack) model, released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The adaptation removes the axe and fits the upper body behind the counter. The grey beard, glasses, cartridge holder, nameplate, rig and three animations were created for the game.

Edit `art_source/rook/rook.blend` or rebuild it with `art_source/rook/build_rook.py`. The game uses `assets/npc/rook.glb` with `scripts/rook.gdshader`.

## Soldiers and animations

`assets/enemies/guard.glb` combines the following assets. Include these credits and modification notes when distributing the [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) materials.

- DanlyVostok (1799danly) – [Military tactical suit (LowPolyGameReady)](https://sketchfab.com/3d-models/military-tactical-suit-lowpolygameready-ef698ce36b1545a78ce592dd3db4c7ed), CC BY 4.0. Uniform, body, gear, skeleton and textures.
- BAMEN – [FREE Military Soldier RIGGED](https://sketchfab.com/3d-models/free-military-soldier-rigged-e9c56308a67d4a3db62e914fafa4d198), CC BY 4.0. Intermediate rig for animation transfer.
- Ian Mason, Sebastian Starke and Taku Komura – [100STYLE](https://zenodo.org/records/8127870), CC BY 4.0. Motion capture for the lower-body running cycle.
- Quaternius – [Universal Animation Library](https://quaternius.com/packs/universalanimationlibrary.html) 1 and 2 Standard, [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Idle, running, melee, hit and fall animations.

The two source files come from the [IRONLINE project](https://github.com/cktang88/3d-fps) [character library](https://github.com/cktang88/3d-fps/tree/main/public/assets/models/characters). Its contributors converted `soldier_tac.glb` textures to WebP, retargeted clips in `soldier.glb` to a shared skeleton and looped the motion capture data. See the [original credits](https://raw.githubusercontent.com/cktang88/3d-fps/main/README.md).

`art_source/yard/build_soldier.py` standardizes scale and bone orientation, transfers five clips to the tactical model, blends running motions and adjusts the headset, gaze, hand poses and boot contact. The game varies melee and fall animation speeds.

The runner and heavy use recolored uniform parts and different proportions. `art_source/yard/build_gear.py` creates custom headgear, harness, scarf and armor in Blender. `scripts/enemy_gear.gd` attaches them to the animated bones.

`assets/enemies/krait.glb` reuses the soldier skeleton, mask, eyes, boots and some animations. `art_source/yard/build_krait.py` creates the fighter’s body, red and gold gear, gloves, headband and custom moves in Blender, including the guard, feint, dash, flying knee, sweep, stagger, roar and punch combinations. `art_source/build_ring.py` synthesizes the entrance, gong and charge sounds. `art_source/build_krait_audio.py` synthesizes the Bloodlust loop and combat cues and layers the existing grunt recordings 4–6 for the roar.

## Industrial yard

Materials in `assets/yard` use the [Poly Haven CC0 license](https://polyhaven.com/license).

- Ground and walls – [Concrete Floor Damaged 01](https://polyhaven.com/a/concrete_floor_damaged_01), [Worn Asphalt](https://polyhaven.com/a/worn_asphalt), [Concrete Wall 004](https://polyhaven.com/a/concrete_wall_004), [Factory Brick](https://polyhaven.com/a/factory_brick).
- Metal surfaces – [Rusty Painted Metal](https://polyhaven.com/a/rusty_painted_metal), [Rusty Metal Shutter](https://polyhaven.com/a/rusty_metal_shutter), [Rusty Corrugated Iron](https://polyhaven.com/a/rusty_corrugated_iron).
- Sky – [Kloofendal 38d Partly Cloudy (Pure Sky)](https://polyhaven.com/a/kloofendal_38d_partly_cloudy_puresky). The game adjusts the color and brightness for the night scene.

## Music

MintoDog – [Heavy Battle 1](https://opengameart.org/content/heavy-battle-1), [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The original stereo Ogg Vorbis recording is in `assets/music/heavy_battle_1.ogg`. The game controls looping and volume.

## Sound recordings

The Freesound recordings below are available under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). `art_source/audio` stores the high-quality public MP3 previews by Freesound ID. `art_source/mix_audio.py` trims, filters, pitch-shifts and layers them into 44.1 kHz, 16-bit WAV files.

| Use | Creator and source |
| --- | --- |
| Revolver shot and stereo reflections | Jon285 – [357Mag.wav](https://freesound.org/people/Jon285/sounds/49512/) and Shark_Anthony – [357 Magnum Revolver Gunshot with Tail](https://freesound.org/people/Shark_Anthony/sounds/683175/) |
| Mechanical clicks, dry fire and hits | AugustSandberg – [Revolver Reload](https://freesound.org/people/AugustSandberg/sounds/508744/) |
| Casings hitting concrete | Anthousai – [bullet shells – handfull](https://freesound.org/people/Anthousai/sounds/337236/) |
| Footsteps, stops and landings | ralph.whitehead – [Footsteps Running On Concrete Floor Fast Pace](https://freesound.org/people/ralph.whitehead/sounds/565708/) and sturmankin – [concrete_17c_boots_run](https://freesound.org/people/sturmankin/sounds/272301/) |
| Clothing, gear and sliding | xkeril – [Clothes movements](https://freesound.org/people/xkeril/sounds/788342/) and Michael Klier – [Bundeswehr Bag](https://freesound.org/people/Michael%20Klier/sounds/264653/) |
| Impact and damage | MuteLoops – [Damp Sock Body Hits](https://freesound.org/people/MuteLoops/sounds/520943/) and insanity54 – [body_hit](https://freesound.org/people/insanity54/sounds/276600/) |
| Player and enemy pain sounds | MrFossy – Voice Adult Male Pain Grunts [01](https://freesound.org/people/MrFossy/sounds/547203/), [07](https://freesound.org/people/MrFossy/sounds/547205/), [12](https://freesound.org/people/MrFossy/sounds/547195/), [13](https://freesound.org/people/MrFossy/sounds/547192/), [17](https://freesound.org/people/MrFossy/sounds/547196/) and [18](https://freesound.org/people/MrFossy/sounds/547197/) |
