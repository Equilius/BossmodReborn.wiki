## Abstract Component
Abstract classes can be useful when you have components that don't differ too much to create a baseline without having to duplicate code
### Example
In this example, they all share the same `AddAIHint` function; an abstract class allows us to create a baseline so each component doesn't need to repeat this function override
```C#
abstract class MightyBlorpStack(BossModule module, uint icon, AID aid, float radius, float activation) : Components.StackWithIcon(module, icon, aid, radius, activation) {
    public override void AddAIHints(int slot, Actor actor, PartyRolesConfig.Assignment assignment, AIHints hints) {
        base.AddAIHints(slot, actor, assignment, hints);

        // If the player is a stack, keep them on the bosses hitbox
        if (Stacks.FindIndex(s => s.Target == actor) is var iStack && iStack >= 0) {
            var boss = Module.PrimaryActor;
            hints.GoalZones.Add(p => p.InDonut(boss.Position, 4.0f, 7.0f) ? 5.0f : 0.0f);
        }
    }
}
class MightyBlorpStack1(BossModule module) : MightyBlorpStack(module, (uint)IconID.MightyBlorpStack1, AID.MightyBlorpStack1, 6.0f, 5.0f);
class MightyBlorpStack2(BossModule module) : MightyBlorpStack(module, (uint)IconID.MightyBlorpStack2, AID.MightyBlorpStack2, 5.0f, 5.0f);
class MightyBlorpStack3(BossModule module) : MightyBlorpStack(module, (uint)IconID.MightyBlorpStack3, AID.MightyBlorpStack3, 4.0f, 5.0f);
```