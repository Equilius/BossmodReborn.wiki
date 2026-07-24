## Common way of cleaning up AOEs
It's very common for components to clear up a group of AOEs by just listening for a single event cast to remove all the AOEs at the same time, since they resolve at essentially the same time. While this is generally a completely fine way of cleaning up AOEs, I dislike it for multiple reasons since I think we should only remove that particular AOE when it actually resolves; sometimes this can be an easier way to clean up AOEs.

### Example
For context, some components will clean up a group of AOEs like this, where maybe 8 small AOE puddles resolve at the same time.
```C#
public override void OnEventCast(Actor caster, ActorCastEvent spell) {
    if ((AID)spell.Action.ID == AID.SpellExample) {
        aoes.Clear();
        NumCasts++;
    }
}
```

> [!TIP]
> Again, it's completely fine to remove AOEs with a single event cast!

# AOEs removal preferred methods
## Removing AOEs by position
You can remove AOEs by position, which will allow you to correctly remove that single AOE at the specific position.
### Example
```C#
public override void OnEventCast(Actor caster, ActorCastEvent spell) {
    if (spell.Action.ID == (uint)AID.SpellExample) {
        if (aoes.Count > 0) {
            aoes.RemoveAll(aoe => aoe.Origin.AlmostEqual(caster.Position, 1));
        }
    }
}
```

> [!CAUTION]
> Ensure the `AlmostEqual` check doesn't overlap with other AOE positions or multiple AOEs resolving at the same position. If this is a problem look at the other ways to remove AOEs instead.

## Removing AOEs by caster instance ID
You can remove AOEs by the checking the caster instance ID of the cast.
### Example
```C#
class Example(BossModule module) : Components.GenericAOEs(module) {
    private List<(ulong casterID, AOEInstance aoeInstance)> aoes = [];

    public override void OnCastStarted(Actor caster, ActorCastInfo spell) {
        if (spell.Action.ID == (uint)AID.SpellExample) {
            aoes.Add((caster.InstanceID, new(new AOEShapeCircle(10.0f), caster.Position, caster.Rotation, Module.CastFinishAt(spell))));
        }
    }

    public override void OnEventCast(Actor caster, ActorCastEvent spell) {
        if (spell.Action.ID == (uint)AID.SpellExample) {
            var index = aoes.FindIndex(aoe => aoe.casterID == caster.InstanceID);
            if (index >= 0) {
                aoes.RemoveAt(index);
            }
        }
    }
}
```

> [!CAUTION]
> Ensure the caster instance ID in the `OnCastStarted` method is the same as the one in `OnEventCast`; otherwise, this will not work, but this rarely happens.

> [!IMPORTANT]
> VBM has to be done like the example shown above. BMR has a built-in casterID field for AOEs, so you don't need to store the casterID inside the `List<(ulong casterID, AOEInstance aoeInstance)> aoes = [];`