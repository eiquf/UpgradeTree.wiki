**This section covers the two primary classes of the system: the NodeTree (the container) and the Node (the data).**

### 🌳 1. NodeTree (The Root Container)
The NodeTree is the authoritative instance of your upgrade system. It acts as a database and a parent for all nodes.

**Responsibilities:**
> Ownership: Manages the lifecycle of all Node instances (Creation/Deletion).

> ID Registry: Stores a global list of strings used to validate and populate the [NodeID] dropdowns.

> Source of Truth: All editor tools and runtime UI systems should reference the NodeTree as the starting point.

* Nodes: List of all Node sub-assets belonging to this tree.
* IDs: Registry of valid string identifiers for consistency.
* ProgressionProvider: The bridge to your save system and currency logic

### 🍃 2. Node (The Data Unit)
A Node represents a single skill, technology, or upgrade. It contains metadata, visual data, and logic requirements.

**Key Rules:**
>No Independence: Nodes should never exist or be modified outside the context of their parent NodeTree.

>Sub-Asset Storage: By default, nodes are stored inside the NodeTree file to prevent project clutter.

**Properties:**
>Graph Connections: Every node knows its Prerequisites (parents) and NextNodes (children).
>Unlock Logic: Uses Cost and a list of UnlockConditionSO to determine availability.
>Custom Stats: The SkillSO slot holds your custom gameplay variables (e.g., Damage, Speed).

***
<details>
<summary>📦 View NodeTree.cs Source</summary>

```csharp
using System.Collections.Generic;
using UnityEngine;

namespace Eiquif.UpgradeTree.Runtime
{
    [CreateAssetMenu(fileName = "NodeTree", menuName = "UpgradeTree/NodeTree")]
    public class NodeTree : ScriptableObject
    {
        public List<Node> Nodes = new();
        public List<string> IDs = new();

        public ProgressionProviderSO ProgressionProvider;
        public UnlockConditionSO UnlockCondition;
    }
}
</details>

<details>
<summary>📄 View Node.cs Source</summary>

```csharp
using System.Collections.Generic;
using UnityEngine;

namespace Eiquif.UpgradeTree.Runtime
{
    public class Node : ScriptableObject
    {
        [Header("Info")]
        [SerializeField] private NodeID _id;
        [SerializeField] private string _displayName;
        [SerializeField, TextArea(3, 6)] private string _description;

        [Header("Graph")]
        public List<Node> NextNodes = new();
        public List<Node> PrerequisiteNodes = new();

        [Header("Requirements")]
        [SerializeField] private int _cost;
        [SerializeField] private int _parentLevelUnlock;
        public bool _unlockIfParentMax = true;

        [Header("Other")]
        [SerializeField] private SkillSO _stats;
        [SerializeField] private Sprite _icon;
        [SerializeField] private Sprite _frame;
        public Vector2 position;

        [SerializeField] private List<UnlockConditionSO> _conditions = new();
        
        // Properties
        public NodeID ID => _id;
        public string Name => _displayName;
        public SkillSO Stats => _stats;
        public bool IsRoot => PrerequisiteNodes == null || PrerequisiteNodes.Count == 0;
    }
}
</details>