TODO: Seems like many of the answers are in https://github.com/ShiningForceCentral/SF2DISASM/pull/28. Just need to parse the data and possibly complete the PR first.

***

Documenting how spell animations are known to work.

# References
* [battlesceneengine_2.asm](https://github.com/ShiningForceCentral/SF2DISASM/blob/build/standard/disasm/code/gameflow/battle/battlescenes/battlesceneengine_2.asm)
    * Subroutine [spellanimationSetup_Bolt](https://github.com/ShiningForceCentral/SF2DISASM/blob/5968bddcdccbc20013ea5e78db0f0a14eaee77ac/disasm/code/gameflow/battle/battlescenes/battlesceneengine_2.asm#L1847)
    * Subroutine [spellanimationUpdate_Bolt](https://github.com/ShiningForceCentral/SF2DISASM/blob/5968bddcdccbc20013ea5e78db0f0a14eaee77ac/disasm/code/gameflow/battle/battlescenes/battlesceneengine_2.asm#L6162C1-L6162C26)
* [boltanimdata.asm](https://github.com/ShiningForceCentral/SF2DISASM/blob/build/standard/disasm/data/graphics/battles/spells/animations/boltanimdata.asm)

# Outstanding Questions
1. Using boltanimdata.asm as the proof-of-concept:
    1. ([Link](https://github.com/ShiningForceCentral/SF2SpellAnimationEditor/wiki/_new#11-bolt-anim-structure)) What does the data in boltanimdata.asm indicate? Is is per-frame animation data or something else (more like particle behaviour data?)
    2. ([Link](https://github.com/ShiningForceCentral/SF2SpellAnimationEditor/wiki/Documentation#12-modifiability-of-bolt-anim) How much of the spell can be modified just in boltanimdata.asm, vs having to modify spellanimationSetup_Bolt & spellanimationUpdate_Bolt? i.e. how much of the spell can be 'scripted'
2. Looking at spells in general:
    1. ([Link](https://github.com/ShiningForceCentral/SF2SpellAnimationEditor/wiki/Documentation#21-structure-of-all-spells)) How similar is the structure of all spells? Are they structured similarly to Bolt (spellanimationSetup_X, spellanimationUpdate_X, commandList)?
    2. ([Link](https://github.com/ShiningForceCentral/SF2SpellAnimationEditor/wiki/Documentation#22-similarity-of-commandlists)) Are the "commandLists" (i.e. boltanimdata.asm) structured the same for all spells?
    3. ([Link](https://github.com/ShiningForceCentral/SF2SpellAnimationEditor/wiki/Documentation#23-commandlists-separate-files)) Can the code for the "commandLists" be moved into their own files (just like boltanimdata.asm)?
    4. ([Link](https://github.com/ShiningForceCentral/SF2SpellAnimationEditor/wiki/Documentation#24-including-evocations)) Can we expand to include invocations as well? (Are they just specialised spells)
3. Looking to expand to support new spells:
    1. ([Link](https://github.com/ShiningForceCentral/SF2SpellAnimationEditor/wiki/Documentation#31-creating-new-spells)) Can new spells be created?
    2. ([Link](https://github.com/ShiningForceCentral/SF2SpellAnimationEditor/wiki/Documentation#32-separating-all-spell-logic)) Can the code for spells be moved to their own files (i.e. spellanimationSetup_X, spellanimationUpdate_X)?
    

## 1. Bolt Anim Proof-Of-Concept
### 1.1. Bolt anim Structure
`NOT VERIFIED`

From [boltanimdata.asm](https://github.com/ShiningForceCentral/SF2DISASM/blob/build/standard/disasm/data/graphics/battles/spells/animations/boltanimdata.asm). With some help from ChatGPT, we have the following assumption that this list of data represents 8 bytes per-frame:
>     0. Frame Y-offset
>     1. Frame X-offset
>     2. Frame duration or delay
>     3. Tile index base (the tile to render)
>     4. Draw Flags (v/h flip, ???)
>     5. Tile Map Offset or index (what does this refer to, specifically)
>     6. Frame Flags (loop, end, etc)
>     7. Destination plane / layer (i.e. (foreground or background)
Not sure how reliable this information is though - ie. From boltanimdata.asm, assuming 8 bytes-per-frame. Byte 0 seems to have 2 fixed values ($0 or $FF) which does not seem to fit with byte 0 being a position offset. Additionally, each list appears to be an odd number of bytes in total (re: bolt and blaze).
![image](https://github.com/user-attachments/assets/09969702-79d7-4fca-8e73-3ef865f90fe4)

### 1.2. Modifiability of Bolt Anim
`NOT VERIFIED`
Depends on the structure of boltanimdata.asm and/or how much is controlled inside spellanimationSetup_Bolt & spellanimationUpdate_Bolt

## 2. Spells in General
### 2.1. Structure of All Spells
`NOT VERIFIED`
Possibly. At a glance, spells have a similar structure (spellanimationSetup_X, spellanimationUpdate_X, commandList). The real answer lies within how unique the spell setup/update is.
In our context, success might be enough that the "commandLists" all have similar structure/functionality (see next item).

### 2.2 Similarity of CommandLists
`NOT VERIFIED`
Each spell appears to have a similar 'commandList' (at the end of the spellanimationSetup_X subroutine). Not yet verified if they have the same structure and functionality.

### 2.3. CommandLists Separate Files
`NOT VERIFIED`
It was done with boltanimdata.asm so why not with others?

### 2.4. Including Evocations
`NOT VERIFIED`
Not yet investigated

## 3. New Spells
### 3.1. Creating new spells
`NOT VERIFIED`
Not yet investigated

### 3.2 Separating all spell logic
`NOT VERIFIED`
Not yet investigated.
Would this compromise the 1:1 nature of repackaging an unmodified rom?