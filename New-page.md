## Common way of cleaning up AOEs
It's very common for components to clear up a group of AOEs by just listening for a single event cast to remove all the AOEs at the same time, since they resolve at essentially the same time. While this is generally a completely fine way of cleaning up AOEs, I dislike it for multiple reasons since I think we should only remove that particular AOE when it actually resolves.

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
> Again, it's completely fine to remove AOEs with a single event cast; I just dislike it.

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

// warning, ensure the equal check won't overlap with other positions or multiple aoes are not resolving at the same position, if this is a problem look at the other ways to remove aoes instead






Removing aoes on eventcast using position - include other version of using caster instanceID as well, but put a warning saying this doesn't work if the event cast comes from a different caster which can happen