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
The format of the following entries is `flagname (default)`.
## `DropTranslation (True)`
Whether or not this pickup will inherit the player's [translation](https://zdoom.org/wiki/Translation) string.
## `FitsInBackpack (True)`
Whether or not this pickup can be placed into an `HDBackpack`.
## `MultiPickup (False)`
Whether or not this pickup can be picked up in bulk by holding [USE]. The type `HDWeapon` behaves as though this flag is always set to false. 
## `IsBeingPickedUp (False)`
Read and set by `GrabThinker`, prevents redundantly executing `GrabThinker.Grab()` multiple times. 
## `CheatNoGive (False)`
Prevents an item from being given to the player or appearing in the loadout editor.
## `MustShowInMagManager (False)`
Whether or not an item appears in the magazine manager. 
## `NotInPockets (False)`
Flag used for calculating pocketspace; when true, an item is excluded from `HDPickup.PocketSpaceTaken()`'s result.
## `NeverShowInPickupManager (False)`
Prevents an item from being shown in your pickup manager. 
## `FullCoverage (False)`
Coverage flag for wearables.
## `BodyCoverage (False)`
Coverage flag for wearables.
## `FaceCoverage (False)`
Coverage flag for wearables.
## `NoRandomBackpackSpawn (False)`
Prevents an item from appearing in wild HDBackpack spawns.
# Properties
The format of the following entries is `<type>variablename:propertyname (default)`.
## `<double>bulk:bulk (0)`
The bulk value per one of this pickup.
## `<int>maxunitamount:maxunitamount (1)`
The maximum amount of this item a pickup can hold.
## `<string>refid:refid ("")`
The unique, 3 character string used for this item by loadout strings.
## `<int>wornlayer:wornlayer (0)`
The layer this equipment is worn on. Used to prevent wearing multiple of items that take up the same space, like armor.
## `<int>overlaypriority:overlaypriority (0)`
Flag used when attaching wearables to an owner in tandem with `HDPlayerpawn`.