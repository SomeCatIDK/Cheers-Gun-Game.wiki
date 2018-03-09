In this plugin, permissions are given in levels, I recommend low for players, medium for moderators, and high for admins.
Go to the [Commands](https://github.com/ChubbyQuokka/Cheers-Gun-Game/wiki/Command-List) page to see what commands require each permission.

NOTE: If multiple permission levels are specified, either through group inheritance or just accidentally writing more than one, the highest will be used.

All players require the following permission: 
```xml 
<Permission Cooldown="0">gungame</Permission>
```

Players also require one of the following permissions:


```xml
<Permission Cooldown="0">gungame.low</Permission>
```
```xml
<Permission Cooldown="0">gungame.medium</Permission>
```
```xml
<Permission Cooldown="0">gungame.high</Permission>
```
