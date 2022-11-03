# Preface
`HDPickup` is a base class used by items that can be, as the name implies, picked up by the player. `HDPickup` inherits from the GZDoom class [`CustomInventory`](https://zdoom.org/wiki/Classes:CustomInventory).

The following `CustomInventory` flags and default values are set by `HDPickup`:
```
Solid                     (+True),
inventory.invbar          (+True),
inventory.persistentpower (+True),
inventory.interhubamount  (int.MAX),
inventory.maxamount       (1000),
inventory.pickupsound     ("weapons/pocket"),
radius,                   (8)
height,                   (10)
scale,                    (0.8)
noblockmonst              (+True),
notrigger                 (+True),
dontgib                   (+True).
```

The following `HDPickup` flags and default values are set by `HDPickup`:
```
hdpickup.droptranslation (+True),
hdpickup.multipickup     (-False),
hdpickup.fitsinbackpack  (+True),
hdpickup.cheatnogive     (-False),
hdpickup.isbeingpickedup (-False),
hdpickup.bodycoverage    (+True),
hdpickup.bulk            (0),
hdpickup.refid           (""),
hdpickup.maxunitamount   (1),
hdpickup.wornlayer       (0),
hdpickup.overlaypriority (0).
```
# Flags
## `DropTranslation`
Whether or not this pickup will inherit the player's [translation](https://zdoom.org/wiki/Translation) string.
## `FitsInBackpack`
Whether or not this pickup can be placed into an `HDBackpack`.
## `MultiPickup`
Whether or not this pickup can be picked up in bulk by holding [USE]. The type `HDWeapon` behaves as though this flag is always set to false. 
## `IsBeingPickedUp`
Read and set by `GrabThinker`, prevents redundantly executing `GrabThinker.Grab()` multiple times. 
## `CheatNoGive`
Prevents an item from being given to the player or appearing in the loadout editor.
## `MustShowInMagManager`
Whether or not an item appears in the magazine manager. 
## `NotInPockets`
Flag used for calculating pocketspace; when true, an item is excluded from `HDPickup.PocketSpaceTaken()`'s result.
## `NeverShowInPickupManager`
Whether this item is not allowed to appear in the pickup manager. 
## `FullCoverage`
Coverage flag for wearables.
## `BodyCoverage`
Coverage flag for wearables.
## `FaceCoverage`
Coverage flag for wearables.
## `NoRandomBackpackSpawn`
Prevents an item from appearing in wild HDBackpack spawns.
# Properties
The format of the entries below is `variablename:propertyname, <type>; Description.`
## `bulk:bulk`
`<double>`;
The bulk value per one of this pickup.
## `maxunitamount:maxunitamount`
`<int>`;
The maximum amount of this item a pickup can hold.
## `refid:refid`
`<string>`;
The unique, 3 character string used for this item by loadout strings.
## `wornlayer:wornlayer`
`<int>`;
The layer this equipment is worn on. Used to prevent wearing multiple of items that take up the same space, like armor.
## `overlaypriority:overlaypriority`
`<int>`;
Flag used when attaching wearables to an owner in tandem with `HDPlayerpawn`.
# Variables
The format of the entries below is `variablename, <type>; Description`.
## `HDPickupFlags`
`<int>`;
Holds the boolean values of each flagdef (see definitions above).
## `picktarget`
`<actor>`;
The actor picking this pickup up.
## `itemsthatusethis`
`<array<string>>`;
List of items that 'use' this actor. HD uses this list to perform functions like purgeuselessammo.
# Methods
The format of the entries below is `methodname, <returntype>;(<parametertype> parametername, ...); Description.` The keyword `void` is used to denote a lack of a return value or a lack of parameters.
## Virtual Methods
### `Consolidate`
`void`;
`(void)`; Called when changing maps.
### `OnGrab`
`bool`;
`(<actor> grabber)`; Called when a grabbing actor grabs, but before the pickup is pulled.
### `BeforePockets`
`bool`;
`(<actor> other)`; When the item is taken, but just before inventory checks.
### `getbulk`
`double`;
`(void)`; Returns the bulk of this item. Default is `amount` * bulk.
### `RestrictSpeed`
`double`;
`(<double> speedcap)`; Caps the player's max speed, used by wearables.
### `actualpickup`
`void`;
`(<actor> other, <bool> silent=false)`; Actually picks items up. `Silent` determines if a pickup message is logged and a pickup sound is played.
### `SplitPickup`
`void`;
`(void)`; Splits one pickup into multiple; uses `amount` compared against `maxunitamount`. 
### `loadoutconfigure`
`void`;
`(<string> input)`; Parses what would be the amount string of a pickup (text after the `refid` in a loadout string). 
### `GetItemsThatUseThis`
`void`;
`(void)`; For initializing the `itemsthatusethis` array.
### `IsUsed`
`bool`;
`(void)`; Returns True by default. For determining whether or not an item is used.
## GUI Virtual Methods
### `getsbarnum`
`int`;
`(<int> flags=0)`; Returns -1000000 by default; called by `HDStatusBar` for the inventory display.
### `DisplayAmount`
`int`;
`(void)`; Returns `amount` by default.
### `DisplayOverlay`
`void`;
`(<hdstatusbar> sb, <hdplayerpawn> hpl)`; Displays an arbitrary GUI overlay; used by wearables.
### `DrawHudStuff`
`void`;
`(<hdstatusbar> sb, <hdplayerpawn> hpl, <int> hdflags, <int> gzflags)`; Arbitrarily draws information to the HUD; called by `HDStatusBar.DrawItemHUDAdditions()`.
# Definition Progress
```
Not Started  = -,
In Progress  = ~,
Finished     = X.
Flags               X
Properties          X
Variables           X
Methods             ~
Overridden Methods  -
Static Methods      -
Virtual Methods     X
Virtual GUI Methods X
States              -
```