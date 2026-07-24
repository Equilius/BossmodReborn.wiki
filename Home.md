# Knockback AI Tips
## Checking knockback arena map bounds
```c#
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

## Checking knockback arena map bounds & shape checker
Following on from the last code snippet, you can also combine it with various other checks, such as ensuring the knockback doesn't throw the player out of the map and land them in an AOE that will soon resolve.
```c#
var cactus = Module.FindComponent<NeedleStorm>()!.ActiveAOEs(slot, actor).Select(a => (a.Origin, a.Shape, a.Rotation)).ToList();

hints.AddForbiddenZone(p => {
    var direction = (p - origin).Normalized();
    var proj = p + direction * 20.0f;

    return !bounds.Contains(proj - center) || cactus.Any(c => c.Shape.Check(proj, c.Origin, c.Rotation));
}, src.Activation);
```



- voidzones for AI using RayInteract for checking if we go over an AOE
- making knockback AI check
- Removing aoes on eventcast using position - include other version of using caster instanceID as well, but put a warning saying this doesn't work if the event cast comes from a different caster which can happen
- Omen data and other stuff there to get aoe size if unknown and knockback distance etc
- debug data and useful tips such as map size, stayMove hints

Useful components that are common like the stack from DMU, tethers pair to players
Talk about setting up slots use towers from DMU as a guide
abstract class example if stuff is similar i na way look at dungeon one
Talk about editing reference points of objects in list easily

