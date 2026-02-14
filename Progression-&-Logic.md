The system separates Static Data (the Tree) from Dynamic Data (the Player's Save).

1. Progression Provider (ProgressionProviderSO)
This acts as the bridge to your save system.
> IProgressionProvider: Read-only. Used by UI to check if a node is unlocked or affordable.

> IProgressionWriter: Write-access. Used to actually unlock nodes and spend currency.

2. Unlock Conditions (UnlockConditionSO)
Inherit from this class to create custom requirements

```csharp
public class LevelCondition : UnlockConditionSO {
    public int RequiredLevel;
    public override bool CanUnlock(IProgressionProvider provider) => 
        provider.PlayerLevel >= RequiredLevel;
}