### Lobby

To get started with Gun Game, you must create a lobby. This must be inclosed and the player should not be able to leave it. This is where players will spawn in when they join, and when the rounds finish.

To create the lobby, use /gg setlobby. This command sets the lobby to your current position.

### Spawn Positions

After you create the lobby, you need to create some spawn positions for your players, these positions are where the players will spawn once the round starts, and when the player respawns. These are used in a Round-Robin configuration, where it cycles through the spawn points in the order they were set.

To set a spawn position, use /gg setspawn. This will set an additional spawn position to your current location.

### Weapons Ladder

After you have created the spawn positions and lobby, you need to create the weapons ladder.

The weapons ladder is pretty simple to create. In the config, every weapon ends with a comma as long as it is not the last in the list. You DO need to specify the iron sights for that weapon if it does not use a sight. You also need to specify a fire mode that the gun starts in, the fire modes are 'AUTO', 'BURST', 'SEMI', and 'SAFETY'. 

The example below starts with a Maplestrike with Iron Sights and a Vertical Grip. It then transitions into a Grizzly with an 8x Scope and a Bipod. Each having two additional magazines to the one in the gun.
```json
 "PrimaryLadder": [
      {
        "ID": 363,
        "Ammo": 30,
        "MagazineAmount": 2,
        "Magazine": 6,
        "Sight": 364,
        "Tactical": 0,
        "Grip": 8,
        "Barrel": 0,
        "Firemode": "AUTO"
      },
      {
        "ID": 297,
        "Ammo": 5,
        "MagazineAmount": 2,
        "Magazine": 298,
        "Sight": 21,
        "Tactical": 0,
        "Grip": 143,
        "Barrel": 0,
        "Firemode": "SEMI"
      }
  ]