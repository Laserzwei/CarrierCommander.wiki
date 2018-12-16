# Mod conflict resolving
If any other mod you have installed / want to install, utilizes the following Vanilla files:

/data/scripts/entity/init.lua

/data/scripts/entity/shipfounder.lua

Then you are likely to run into mod conflicts.

***

In case of **/shipfounder.lua**: **(not required for CC1.10.1 / beta 0.20 Avorion)**

Go to /Avorion/data/scripts/entity/shipfounder.lua and open it in your favorite text editor(e.g. Notepad++). Only one line has to be modified, but it's crucial for alliance ships to be able to use the CC mod.

In line 140 (vanilla, 0.19.1) replace the line

> ship:addScript("entity/claimalliance.lua")

with
> ship:addScriptOnce("entity/claimalliance.lua")

If it has "addScriptOnce" already: good. Nothing needs to be done. If it's not in line 140, look around and make sure it nowhere says "ship:**addScript**("entity/claimalliance.lua")", always says **addScriptOnce**

***

In case of **/init.lua**:

The Carrier Command mod requires the following code to be present inside **init.lua**:

```LUA
-- Carrier Command Mod
if entity.isShip then
    if entity.allianceOwned then
        entity:addScriptOnce("mods/CarrierCommander/scripts/entity/CarrierCommander.lua")
    end
    if entity.playerOwned then
        entity:addScriptOnce("mods/CarrierCommander/scripts/entity/CarrierCommander.lua")
    end
end
-- Carrier Command Mod end
```
Most preferably at the end of the file. Make sure it is still in there after all (other) mods have been installed.

With this most mods should be (kept) compatible with the Carrier Command mod.

