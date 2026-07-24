# Knockback AI Tips
## Checking knockback arena map bounds

```c#
public override void AddAIHints(int slot, Actor actor, PartyRolesConfig.Assignment assignment, AIHints hints) {

}
```

    public override void AddAIHints(int slot, Actor actor, PartyRolesConfig.Assignment assignment, AIHints hints) {
        foreach (var src in Sources(slot, actor)) {
            if (!IsImmune(slot, src.Activation)) {
                var origin = src.Origin;
                var center = Arena.Center;
                var bounds = Arena.Bounds;

                var sludgeVoidZones = Module.FindComponent<SludgeVoidZone>()!.ActiveAOEs(slot, actor).Select(a => (a.Origin, a.Shape, Size: 6.0f))
                    .Concat(Module.FindComponent<Sludge1VoidZone>()!.ActiveAOEs(slot, actor).Select(a => (a.Origin, a.Shape, Size: 5.0f)))
                    .Concat(Module.FindComponent<Sludge2VoidZone>()!.ActiveAOEs(slot, actor).Select(a => (a.Origin, a.Shape, Size: 4.0f)))
                    .ToList();

                hints.AddForbiddenZone(p => {
                    var direction = (p - origin).Normalized();
                    var proj = p + direction * 15.0f;

                    if (!bounds.Contains(proj - center)) {
                        return true;
                    }

                    foreach (var sludgeZone in sludgeVoidZones) {
                        if (Intersect.RayCircle(p, direction, sludgeZone.Origin, sludgeZone.Size) <= 1000.0f) {
                            return true;
                        }
                    }

                    return false;
                }, src.Activation);
            }
        }
    }




- voidzones for AI using RayInteract for checking if we go over an AOE
- making knockback AI check
- Removing aoes on eventcast using position - include other version of using caster instanceID as well, but put a warning saying this doesn't work if the event cast comes from a different caster which can happen
- Omen data and other stuff there to get aoe size if unknown and knockback distance etc
- debug data and useful tips such as map size, stayMove hints

Useful components that are common like the stack from DMU, tethers pair to players
Talk about setting up slots use towers from DMU as a guide
abstract class example if stuff is similar i na way look at dungeon one
Talk about editing reference points of objects in list easily

