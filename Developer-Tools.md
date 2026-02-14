### The **[NodeID]** Attribute
To avoid "Magic Strings" and typos, use the **[NodeID]** attribute. 
It generates a dropdown menu of all IDs found in a specific tree.

```csharp
public class SkillManager : MonoBehaviour {
    [SerializeField] private NodeTree _tree;
    
    [SerializeField, NodeID(nameof(_tree))] 
    private string _startingSkill; 
}
***
