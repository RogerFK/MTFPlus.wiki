## Welcome to the MTFPlus wiki! Here you may find out info about the plugin and example classes some users and I contributed. Feel free to contribute your own classes by any means!

## Info about the plugin

**Q: Hey can I use DamagePerc-**

A: Yes. You can even publish a plugin that uses it on every single role. I don't even care if you mention me or not.

**Q: It doesn't load any class!**

A: Make sure every single class is in the MTFplus folder that was generated.

Cool, no more questions? If you have any, shot me a DM or just post it in plugin-bugs or plugin-support in the [Smod2 Discord](https://discord.gg/8nvmMTr) or [in my own Discord.](https://discord.gg/xU8YK8C) 

# Example classes

**_Reminder:_** You don't need to place the Max, Probability, HP, broadcast, etc. values! They will use the default values as stated here --> https://github.com/RogerFK/MTFPlus#default-values

**For lazy people**: [Every ItemType is listed here.](https://github.com/Grover-c13/Smod2/wiki/Enum-Lists) You can also use numerical values, but since this gets reloaded each round and it gets loaded in the loading screen it shouldn't cause massive performance issues for potat PCs.

`medic.txt` *by RogerFK (but literally everybody thought of this one hehe)*
```yaml
Inventory: SENIOR_GUARD_KEYCARD, P90, RADIO, DISARMER, MEDKIT, MEDKIT, MEDKIT, MEDKIT
Max: 2
Probability: 80
```
`Demoman.txt` *by RogerFK*
```yaml
Inventory: SENIOR_GUARD_KEYCARD, P90, RADIO, DISARMER, FRAG_GRENADE, FRAG_GRENADE, FRAG_GRENADE, FLASHBANG
Probability: 50
Broadcast: Time to blow up the <s>Facility</s> SCPs!
HP: 130
```
`Debugger` *by RogerFK*
```yaml
Inventory: MTF_COMMANDER_KEYCARD, MP4, RADIO, MEDKIT, WEAPON_MANAGER_TABLET, WEAPON_MANAGER_TABLET, WEAPON_MANAGER_TABLET, WEAPON_MANAGER_TABLET
Probability: 100
Broadcast: Use your tablets to re-contain SCP-079!
```

## ItemManager classes (REQUIRES ITEMMANAGER)

`Shotgun-Heavy` *by RogerFK, inspired by Reddking* (needs [HS8](https://github.com/Androxanik/HS8))
```yaml
Inventory: MTF_LIEUTENANT_KEYCARD, IM:101, LOGICER, RADIO, MEDKIT, MEDKIT, FLASHBANG, FLASHBANG
Role: NTF_LIEUTENANT
Probability: 30
Broadcast: You are the <b><color=#e07b7b>Heavy</color></b>. The MP7 you carry is a shotgun, and you have more <color=#00c828>HP</color>.
Ammo5: 200
Ammo7: 200
Ammo9: 500
HP: 240
```
`Defib-Med` *by RogerFK* (needs [Defibrillator](https://github.com/galaxy119/Defibrillator))
```yaml
Inventory: SENIOR_GUARD_KEYCARD, P90, RADIO, DISARMER, MEDKIT, MEDKIT, IM:106, IM:106
Role: NTF_LIEUTENANT
Probability: 40
Broadcast: You are the <b><color=#e07b7b>Medic</color></b>. The tablets you carry are defibrillators, and you have more HP
HP: 150
```
`Epic-Grenadier` *by RogerFK* (needs [this GrenadeLauncher](https://github.com/galaxy119/GrenadeLauncher/releases))
```yaml
Inventory: SENIOR_GUARD_KEYCARD, IM:107, COM15, RADIO, MEDKIT, MEDKIT, FRAG_GRENADE, FRAG_GRENADE
Role: NTF_LIEUTENANT
Probability: 40
Broadcast: You are the <b><color=#e07b7b>Grenadier</color></b>. Your primary weapon is a Grenade Launcher, and you have more HP.
HP: 150
```
`Specialist.txt` *by RogerFK* (needs [TranqGun](https://github.com/galaxy119/SCP-TranquilizerGun))
```yaml
Inventory: MTF_COMMANDER_KEYCARD, E11_STANDARD_RIFLE, IM:105, MICROHID, RADIO, FLASHBANG, MEDKIT, WEAPON_MANAGER_TABLET
Max: 2
Role: NTF_LIEUTENANT
Probability: 25
Ammo5: 150
Ammo7: 300
Ammo9: 100
Broadcast: <i><b>You are the <u><color=#60D>Specialist</color></u>. Your task is to eliminate SCP threats.</b></i>
```

***