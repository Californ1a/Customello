# Steam Workshop Character Package

This folder is an example of the contents of a Steam Workshop item that adds a single
playable character to the game. A real WORKSHOP character has exactly this layout.

The exact same folder structure can be put manually in 
AppData\LocalLow\poncle\Vampire Survivors\CustomCharacters
to load the character as a CUSTOM one instead, that simply means that the character can
only be used locally.

## Layout

```
<workshop_item_folder>/
  character.json        # required - stats + visuals (same schema as a base-game character)
  sprites/              # required - loose walk-animation frames
    exampleHero_01.png
    exampleHero_02.png
    exampleHero_03.png
    exampleHero_04.png
  charsel.png           # optional - dedicated character-select art (falls back to frame 1)
  
  skins/				# optional - for additional character skins
	<skinName>/
	   sprites/			
		  exampleHero_01.png
		  exampleHero_02.png
		  exampleHero_03.png
		  exampleHero_04.png
		charsel.png
```

## character.json

`character.json` is a JSON array of "level" entries, identical in structure to one entry in
the base game's character data:

- Index 0 is the full level-1 definition (identity, visuals, base stats).
- Each later entry is a per-level delta: it has a `level` and only the fields that change at
  that level (numeric fields are added on top of the running value, e.g. `power`, `growth`).

### Key fields

| Field                                         | Meaning                                                                                                                                                                                                                                                                                                                           |
|-----------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `prefix`,`charName`, `surname`, `description` | Display text shown in the UI. Can be localised using localization.json                                                                                                                                                                                                                                                            |
| `startingWeapon`                              | Weapon the character starts with (a `WeaponType` name, e.g. `WHIP`).                                                                                                                                                                                                                                                              |
| `spriteName`                                  | The first walk frame, including the `.png` suffix (e.g. `exampleHero_01.png`). The animation prefix is derived from this by removing the trailing `01.png`.                                                                                                                                                                       |
| `walkingFrames`                               | Number of walk frames (here 4 -> frames `01`..`04`).                                                                                                                                                                                                                                                                              |
| `walkFrameRate`                               | Walk animation frames-per-second (defaults to 8 if omitted).                                                                                                                                                                                                                                                                      |
| `characterController`                         | Optional. Name of an existing `CharacterController` subclass to attach so the Workshop character mimics that character's behaviour (e.g. `CharacterControllerGenevieve`). Omit or set null to use the generic base controller. If the named controller does not exist in the build, the loader falls back to the base controller. |
| stat fields                                   | `maxHp`, `armor`, `regen`, `moveSpeed`, `power`, `area`, `speed`, `duration`, `amount`, `luck`, `growth`, `greed`, `magnet`, `revivals`, `curse`, `price`, ... same meaning as base-game characters.                                                                                                                              |
| `exWeapons`, `exAccessories`, `hiddenWeapons` | Lists of weapon types to get the character to start with extra or hidden active/passive weapons. IDs can be found on https://vampire.survivors.wiki/                                                                                                                                                                              |
| `addedArcanas`, `extraArcanas`                | Lists of arcana types the character will start with. Use the extra list to have the arcanas do not count towards the limit. IDs can be found on https://vampire.survivors.wiki/                                                                                                                                                                                  |
| `addedSkillCards` | List os SkillCard types the character will start with (Survarot trigger skills).                                                                                                                                                                                                                                                  |
| `bloodColor`                               | A hex color string to change the color of the particles emitted when receiving damage |
| `ignoreWalls`                               | Set to true to ignore collision with walls |
| `alwaysLoopWalkingAnimation`                               | Set to true to keep playing the walking animation even when standing still                                                                                                                                                                                                                                                                             |
| `weakenStartingEvolution`                               | Set to true in case you want to add a whiff of balancing to characters starting with an evolved weapon (the weapon's base attack is reduced by 90%; it recovers 2% of its base attack every time the character levels up, therefore returning to normal when you hit level 46)  |


## Sprite naming convention

Walk frames are loose PNG files inside `sprites/`. The name of each file (without the
extension) is the sprite name the game looks up, and the frames MUST be named:

```
<prefix><NN>.png
```

- `<prefix>` is `spriteName` with the trailing `01.png` removed. For `spriteName`
  `exampleHero_01.png` the prefix is `exampleHero_`.
- `<NN>` is the frame number, 2-digit zero-padded, starting at `01` and contiguous up to
  `walkingFrames`. For 4 frames that is `01`, `02`, `03`, `04`.

So this example expects: `exampleHero_01.png`, `exampleHero_02.png`, `exampleHero_03.png`,
`exampleHero_04.png`.