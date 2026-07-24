## Read, Modify, Write
Useful when you want to get the index of the struct you want to modify
### Example
```C#
for (int i = 0; i < Towers.Count; i++) {
    var tower = Towers[i];
    BitMask forbiddenPlayers = default;

    for (var k = 0; k < debuffs.Length; ++k) {
        var playerDebuff = debuffs[k];
        if (i == dupeIndex) {
            if (playerDebuff != Elements.NO_ELEMENT) {
                forbiddenPlayers.Set(k);
            }
        } else {
            if (playerDebuff == Elements.NO_ELEMENT) {
                forbiddenPlayers.Set(k);
                continue;
            }

            var targetElement = towerOrder[(towerOrder.IndexOf(playerDebuff) + set + 1) % 3];
            if (targetElement != towerElements[i]) {
                forbiddenPlayers.Set(k);
            }
        }
    }
    
    tower.ForbiddenSoakers = forbiddenPlayers;
    Towers[i] = tower;
}
```

## In-place Mutation
Useful when you don't need a specific index and just want to return a group with the same change
### Example
```C#
var aoeTimer = WorldState.FutureTime(5.9f);
foreach (ref var aoe in CollectionsMarshal.AsSpan(aoes)) {
    if (aoe.Activation < aoeTimer) {
        aoe.Risky = true;
    }
}
```
