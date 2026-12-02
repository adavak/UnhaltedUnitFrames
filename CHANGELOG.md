## V12.1.10
- Updated Interface for 12.1.7.

## V12.1.9
- Fixed a LibSharedMedia error on login. The addon registered a shared-media background texture it does not ship, which newer versions of LibSharedMedia report as an error.

## V12.1.8
- Aura styling no longer raises "Attempt to access forbidden object from code tainted by an AddOn" in combat. The client forbids addon access to aura buttons while auras are secret, so a restyle that gets rejected is now replayed once combat ends.
- Fixed a Lua error on frames switched to their owner's pet. Pet-mode party and raid frames now keep using their owner's group profile instead of failing every profile lookup.

## V12.1.7
- PvP indicator now refreshes immediately when war mode is toggled, instead of waiting for the next faction update. Also fixes a Lua error from registering a misspelled event name.

## V12.1.6
- Noise debuffs (Sated, Exhaustion, Temporal Displacement, etc.) are now automatically excluded from every debuff container that is not backed by explicit SpellIDs.
- New candidate filters that filter strings cannot express:
  - Buffs: Boss Auras, Stealable.
  - Debuffs: Others (Not You), Dispel Types (Magic / Curse / Disease / Poison / Bleed).
- Hidden filters: tokens can now be hidden per container (Player / Others). Hidden tokens are excluded from every matching group, including the automatic defaults.
- Weapon oils and imbues are now displayed as buttons leading the player frame's buffs while active (main hand closest to the buffs), shifting the buffs to make room. No enchants = no shift.
- Can be disabled in General settings. Temporary weapon enchants can still only be cancelled from the default buff icons in the top-right corner.

## V12.1.2
- Aura containers with no filters configured now filter automatically:
  - Buffs: auras cast by the player on friendly units; important auras (Big Defensive, External Defensive, Raid in Combat, Important) on hostile units.
  - Debuffs: shown on hostile units; always visible on player / party / raid frames.
  - Friendly / hostile is determined per frame by can-assist.

## V12.1.1
- Complete zhCN localization.
- Update embedded libraries.

## V12.1.0
- Add Party / Raid Frames.
- Add Dedicated Augmentation Raid Frames.
  - Define rendered frames by Unit Name.
  - All Settings from Raid Frames are supported yet separated.
- Indicators:
  - Added: Ready Check.
  - Added: Resurrect.
  - Added: Threat.
  - Added: Phase.
  - Added: Role.
  - Added: Summon.
  - Fixed: Highlight / Target Overlays breaking when making changes.
- Tags
  - Healer Mana & Healer Mana with Sign.
  - `perhp` tag has been redefined to support statuses.
  - Move to localised `DEAD`.
- Power Bar has `Only Show Healer Mana` option.
- Test Environment Rework.
- Dead & Offline Backdrop Colour.
- Heal Absorbs will reverse grow when selecting `Attach to Missing Health`.
- Added `Unhalted Unit Frames` to Main Menu.
- Added `Interrupt on Cooldown` Colour for Cast Bars.