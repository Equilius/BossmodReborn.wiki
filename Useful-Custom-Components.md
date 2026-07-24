# Custom components
These are components that are commonly used but are not available as part of the `components` library

## Role stack
### Example
```C#
sealed class SlapHappyBaits(BossModule module) : Components.GenericBaitStack(module) {
    public override void OnCastStarted(Actor caster, ActorCastInfo spell) {
        if (spell.Action.ID == (uint)AID.SlapHappyLeftHand) {
            var party = Raid.WithSlot(true, true, true);
            BitMask allowedTanks = default;
            BitMask allowedHealers = default;
            BitMask allowedDDs = default;

            for (int i = 0; i < party.Length; i++) {
                ref var p = ref party[i];

                if (p.Item2.Role == Role.Tank) {
                    allowedTanks.Set(p.Item1);
                }

                if (p.Item2.Role == Role.Healer) {
                    allowedHealers.Set(p.Item1);
                }

                if (p.Item2.Role is Role.Melee or Role.Ranged) {
                    allowedDDs.Set(p.Item1);
                }
            }

            var addedTank = false;
            var addedHealer = false;
            var addedDD = false;

            for (int i = 0; i < party.Length; i++) {
                ref var player = ref party[i];
                var p = player.Item2;

                if (p.IsDead) {
                    continue;
                }

                if (p.Role == Role.Tank) {
                    if (!addedTank) {
                        CurrentBaits.Add(new(caster, p, new AOEShapeCone(100, 22.5f.Degrees()), forbidden: ~allowedTanks));
                        addedTank = true;
                    }
                }

                if (p.Role == Role.Healer) {
                    if (!addedHealer)
                    {
                        CurrentBaits.Add(new(caster, p, new AOEShapeCone(100, 22.5f.Degrees()), forbidden: ~allowedHealers));
                        addedHealer = true;
                    }
                }

                if (p.Role is Role.Melee or Role.Ranged) {
                    if (!addedDD)
                    {
                        CurrentBaits.Add(new(caster, p, new AOEShapeCone(100, 22.5f.Degrees()), forbidden: ~allowedDDs));
                        addedDD = true;
                    }
                }
            }
        }

        if (spell.Action.ID == (uint)AID.SlapHappyRightHand) {
            var target = WorldState.Actors.Find(caster.TargetID);
            if (target == null) {
                return;
            }

            CurrentBaits.Add(new(caster, target, new AOEShapeCone(100, 30.0f.Degrees())));
        }
    }

    public override void OnEventCast(Actor caster, ActorCastEvent spell) {
        if (spell.Action.ID is ((uint)AID.SlapHappyShockingImpactStack) or ((uint)AID.SlapHappyShockwaveRole)) {
            if (CurrentBaits.Count > 0) {
                NumCasts++;
                CurrentBaits.RemoveAt(0);
            }
        }
    }
}
```

## Pair tethers
### Example
```C#
TODO
```

## Witch hunt baits
### Example
```C#
TODO
```