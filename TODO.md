# TODO: Remove non-original characters

We're replacing every character, map and asset that comes from someone else's game or IP with original stuff. This list tracks what's left to do.

> [!NOTE]
> Once all of this is done, the original roster is **Lux** and **Toko** (survivors) and **Evil Lux** (killer), with **Rough Draft** as the only map. We'll want new original characters and maps to fill the gaps. See [Replacements](#replacements) at the bottom.

## Characters to remove

### Sonic (`sonic`), Sega
- [ ] Sprites: `public/Assets/Images/Characters/Survivors/Sonic/`
- [ ] Icon and name art: `UI/sonicicon.png`, `UI/CharacterSelect/sonicname.png`
- [ ] Music: `Musics/sonic_lms.mp3`
- [ ] Card in `public/chars.txt`

### Super Sonic (`supersonic`, dev), Sega
- [ ] Sprites: `public/Assets/Images/Characters/Survivors/SuperSonic/`
- [ ] Icon and name art: `UI/supersonicicon.jpg`, `UI/CharacterSelect/supersonicname.png`
- [ ] Music: `Musics/supersonichero.mp3`
- [ ] Card in `public/chars.txt`
- [ ] Remove the Sonic → Super Sonic transform

### Tails (`tails`), Sega
- [ ] Sprites: `public/Assets/Images/Characters/Survivors/Tails/`
- [ ] Icon and name art: `UI/tailsicon.png`, `UI/CharacterSelect/tailsname.png`
- [ ] Music and sounds: `Musics/tails_lms.mp3`, `Sounds/tailsflightloop.mp3`
- [ ] Card in `public/chars.txt`
- [ ] Bomb code is shared with traps (`backend/routes/traps.py`, `backend/game.py`), so check what else uses it before deleting

### Mario (`mario`), Nintendo
- [ ] Sprites and 3D model: `public/Assets/Images/Characters/Survivors/Mario/` (includes `mario.glb`, `mario.blend` and the luma particles)
- [ ] 3D renderer: `public/js/client/18-mario3d.js`, plus its `<script>` tag in `public/index.html`
- [ ] Check whether `public/vendor/three.min.js`, `GLTFLoader.js` and `SkeletonUtils.js` are still needed after this. If nothing else uses them, remove them too
- [ ] Icon and name art: `UI/marioicon.png`, `UI/CharacterSelect/marioname.png`
- [ ] Music and sounds: `Musics/mariolms.mp3`, `Sounds/mario_jump.wav`, `mario_dive.wav`, `mario_spin_voice.wav`, `mario-fireball.mp3`, `spin_attack_mario.wav`
- [ ] Card in `public/chars.txt`
- [ ] Mario-specific routes in `backend/routes/players.py` and `backend/routes/bundle.py`

### Shadow Mario (`shadowmario`), Nintendo
- [ ] Sprites: `public/Assets/Images/Characters/Killers/ShadowMario/`
- [ ] Name art: `UI/CharacterSelect/shadowmarioname.png`
- [ ] Videos: `Videos/shadowmario_intro.mp4`, `Videos/shadowmario_winscreen.mp4`
- [ ] Music and sounds: `Musics/shadowmario_chasetheme.mp4`, `Sounds/footstep1shadowmario.wav`, `footstep2shadowmario.wav`, `shadowmariosneak.wav`, `shadowmariodive.wav`
- [ ] Card in `public/chars.txt`
- [ ] `WIN_CUTSCENES` entry in `backend/config.py`

### Nyan Cyat (`nyan`, dev), based on Nyan Cat
- [ ] Sprites: `public/Assets/Images/Characters/Survivors/NyanCyat/`
- [ ] Icon and name art: `UI/nyanicon.png`, `UI/CharacterSelect/nyanname.png`
- [ ] Music and sounds: `Musics/nyanlms.mp3`, `Sounds/nyan_homing.wav`
- [ ] Card in `public/chars.txt`
- [ ] Rocket code (`public/js/engine/rockets.js`, `public/js/client/11-rockets.js`, rocket settings in `backend/config.py`) is mostly for Nyan. Keep it if a new character will use rockets, otherwise remove it

### Noelle (`noelle`), from Deltarune
- [ ] Sprites: `public/Assets/Images/Characters/Survivors/Noelle/`
- [ ] Icon and name art: `UI/noelle_icon.PNG`, `UI/CharacterSelect/noelle_name.png`
- [ ] Music and sounds: `Musics/noelle_lms.mp3`, `Sounds/noelle_step.wav`, `noelle_step2.wav`, `noelle_jump.wav`, `sleep_mist.wav`, `icewall.mp3` (check whether anything else uses `icewall.mp3`)
- [ ] Card in `public/chars.txt`
- [ ] Ice wall and sleep mist code in `backend/routes/traps.py`, `backend/game.py`, `backend/routes/snapshot.py`

### Bear5 (`bear5`, dev): confirm whether it's original
- [ ] Decide if Bear5 stays. If it goes:
- [ ] Sprites: `public/Assets/Images/Characters/Killers/Bear5/`
- [ ] Name art and ability icon: `UI/CharacterSelect/bear5name.jpeg`, `UI/Abilities/blank_bear5m1.png`
- [ ] Video: `Videos/bear5_killerintro.mp4` (also used as the win screen)
- [ ] Music: `Musics/bear5chase.mp3`, `Musics/bear5chasetheme.mp3`
- [ ] Card in `public/chars.txt`
- [ ] `WIN_CUTSCENES` entry in `backend/config.py`

## Maps to remove

### Green Hill (`greenhill`), Sega
- [ ] Art: `Levels/Greenhill_Art.png`, `Levels/LevelArt/GreenHill_Art.PNG`, `Levels/greenhill_bg.png`, `Levels/greenhillbg2.png`
- [ ] Hitboxes: `Levels/Hitboxes/GreenHill_hitboxes.png`, `GreenHill_hitboxes_semisolid.png`
- [ ] Level data: `public/js/levels/level_greenhill_hitboxes.js`
- [ ] Music: `Musics/GreenHill_TEMP.mp3`
- [ ] Remove it from `MAPS` in `backend/config.py` and from `public/js/levels/level_pool.js`
- [ ] Green Hill code in `public/js/client/12-game-hooks.js`, `backend/routes/bundle.py`, `tools/build_level.py` (it has a Green Hill-only semisolid rule)

## Code cleanup (every character)
For each removed character, also clean up:
- [ ] Its entry in `CHARACTERS` and `LMS_DURATIONS` in `backend/config.py`
- [ ] Sprite loading: `public/js/client/02-sprites.js`, `public/js/engine/sprites.js`
- [ ] Character select: `public/js/client/06-char-select.js`
- [ ] Audio: `public/js/client/08-audio.js`
- [ ] HUD and ability icons: `public/js/client/09-hud.js`
- [ ] Kit logic: `public/js/client/10-kit-helpers.js`, `14-ability-casts.js`, `16-tick-kits.js`
- [ ] Netcode: `public/js/client/05-net-state.js`, `15-tick-sync.js`, `17-net-tick.js`
- [ ] Engine and rendering: `public/js/engine/engine.js`, `render.js`, `fx.js`, `constants.js`
- [ ] Debug and mod menu: `public/js/client/04-debug-ui.js`
- [ ] Server state and game logic: `backend/state.py`, `backend/game.py`
- [ ] Any unused `STATE_KEYS` in `backend/config.py` (for example `peeling`, `spinning`, `spinwindup`, `super`, `forming`)

A quick way to find what's left (the `tails` hit in `backend/data/blacklist.json` is unrelated, so skip it):
```bash
grep -rniE "sonic|tails|mario|nyan|noelle|bear5|greenhill|luma" public backend tools --exclude-dir=vendor --exclude-dir=Assets
```

## Docs
- [ ] Update the character list in `README.md`
- [ ] Add a changelog entry in `public/changelog.md`

## Replacements
- [ ] Design new original survivors to replace Sonic, Tails, Mario and Noelle
- [ ] Design a new original killer to replace Shadow Mario (and Bear5 if it goes)
- [ ] Make a new original map to replace Green Hill
- [ ] Replace the placeholder music. Every song not made by asa is a placeholder, so check all of `public/Assets/Musics/`
