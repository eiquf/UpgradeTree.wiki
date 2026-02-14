**🍃 Node**
The Node class is the core data container.

**❗CAUTION❗**
Ownership Rule: A Node must not be shared between multiple NodeTrees. All structural changes (creation/deletion) must be performed through the NodeTree or the Visual Editor.

**Data Structure:**
> Identity
* ID: Unique NodeID used for saving and code lookups.
* DisplayName: The name shown in the UI.
> Graph
* Prerequisites: List of parent nodes required to reach this node.
* NextNodes: List of child nodes that become available after this one.
> Logic
* Conditions: List of UnlockConditionSO (e.g., Level, Gold).
* Cost: Price to unlock the node.
> Visuals
* Icon/Frame: Sprites for the UI.
* Colors: Custom colors for Unlocked vs. Unlockable states.