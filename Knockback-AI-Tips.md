# Knockback AI Tips
## Checking knockback arena map bounds
### Example
```C#
public override void AddAIHints(int slot, Actor actor, PartyRolesConfig.Assignment assignment, AIHints hints) {
    foreach (var src in Sources(slot, actor)) {
        if (!IsImmune(slot, src.Activation)) {
            var origin = src.Origin;
            var center = Arena.Center;
            var bounds = Arena.Bounds;

            hints.AddForbiddenZone(p => {
                var direction = (p - origin).Normalized();
                var proj = p + direction * 20.0f;

                return !bounds.Contains(proj - center);
            }, src.Activation);
        }
    }
}
```

## Checking knockback arena map bounds & AOE checker
Following on from the last code snippet, you can also combine it with various other checks, such as:
- Ensuring the knockback doesn't throw the player out of the map as shown already
- Ensuring the knockback doesn't throw the player into an AOE that will soon resolve
### Example
```C#
public override void AddAIHints(int slot, Actor actor, PartyRolesConfig.Assignment assignment, AIHints hints) {
    foreach (var src in Sources(slot, actor)) {
        if (!IsImmune(slot, src.Activation)) {
            var origin = src.Origin;
            var center = Arena.Center;
            var bounds = Arena.Bounds;

            var cactus = Module.FindComponent<NeedleStorm>()!.ActiveAOEs(slot, actor).Select(a => (a.Origin, a.Shape, a.Rotation)).ToList();

            hints.AddForbiddenZone(p => {
                var direction = (p - origin).Normalized();
                var proj = p + direction * 20.0f;

                return !bounds.Contains(proj - center) || cactus.Any(c => c.Shape.Check(proj, c.Origin, c.Rotation));
            }, src.Activation);
        }
    }
}
```

## Checking knockback arena map bounds & going through AOEs
Sometimes we will need to check to ensure the player is not thrown across an active voidzone AOE; if the player passes over this AOE, they will be left with a debuff (damage-down, DOT, etc.). This can be achieved by using `Intersect.RayRect` method or similar ones for that specific shape type.
### Example
```C#
public override void AddAIHints(int slot, Actor actor, PartyRolesConfig.Assignment assignment, AIHints hints) {
    foreach (var src in Sources(slot, actor)) {
        if (!IsImmune(slot, src.Activation)) {
            var tiles = Module.FindComponent<AquaSpear>()!.ActiveAOEs(slot, actor).Select(a => (a.Origin, a.Rotation)).ToList();
            var direction = src.Direction.ToDirection().Normalized();
            var center = Arena.Center;
            var bounds = Arena.Bounds;

            hints.AddForbiddenZone(p => {
                var proj = p + direction * 25.5f;

                if (!bounds.Contains(proj - center)) {
                    return true;
                }

                foreach (var tile in tiles) {
                    if (Intersect.RayRect(p, direction, tile.Origin, tile.Rotation.ToDirection(), 4f, 4f) <= 25.5f) {
                        return true;
                    }
                }

                return false;
            }, src.Activation);
        }
    }
}
```



- Removing aoes on eventcast using position - include other version of using caster instanceID as well, but put a warning saying this doesn't work if the event cast comes from a different caster which can happen
- Omen data and other stuff there to get aoe size if unknown and knockback distance etc
- debug data and useful tips such as map size, stayMove hints

Useful components that are common like the stack from DMU, tethers pair to players
Talk about setting up slots use towers from DMU as a guide
abstract class example if stuff is similar i na way look at dungeon one
Talk about editing reference points of objects in list easily

