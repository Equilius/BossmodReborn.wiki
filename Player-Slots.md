## Player Slots
You can set up player slots by using `Raid.FindSlot()` method, which can be used to easily sort out the party and assign them to specific mechanics such as who should soak what tower. The example below is a common example of it being used.
### Example
```C#
sealed class Example(BossModule module) : Components.CastTowers(module, (uint)AID.TowerExplosion, 4f) {
    private readonly DateTime[] magicVulnerability = new DateTime[PartyState.MaxPartySize];

    public override void OnStatusGain(Actor actor, ref ActorStatus status) {
        if (status.ID == (uint)SID.MagicVulnerabilityUp) {
            var slot = Raid.FindSlot(actor.InstanceID);
            if (slot >= 0) {
                magicVulnerability[slot] = status.ExpireAt;
            }
        }
    }

    public override void OnCastStarted(Actor caster, ActorCastInfo spell) {
        base.OnCastStarted(caster, spell);

        if (spell.Action.ID == WatchedAction) {
            for (var i = 0; i < Towers.Count; i++) {
                Towers.Ref(i).ForbiddenSoakers = Raid.WithSlot()
                    .WhereSlot(player => magicVulnerability[player] > Towers[i].Activation).Mask();
            }
        }
    }
}
```