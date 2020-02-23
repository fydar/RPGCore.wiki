`ItemSlot`s contain an instance of a `StackableItem` or a `UniqueItem`. There are three types of `ItemSlot`, the  `ItemStorageSlot`, `ItemSelectSlot`, and the `ItemToggleSlot`.

## Abstractions

### Item Storage

The `ItemStorageSlot` is used for storing items, whether this is in a players inventory or in a chest in a dungeon.

### Item Selection

The `ItemSelectSlot` is used for selecting other items that are generally contained within `ItemStorageSlot`. The `StackableItem` or `UniqueItem` holds identifiers for every `ItemSelectSlot` that references the contained item.

As an item that's referenced in an `ItemSelectSlot` changes location within a `SlottedInventory` the `ItemSelectSlot` will continue to reference that item.

### Toggling Active Slots

The `ItemToggleSlot` is used for applying **slot behaviours** to a single slot at a time. This is useful for when a player can equip multiple sets of items but only wield one set of items at a time.

![Toggled Items Demo](img/toggled.png)

`ItemToggleSlot`s cannot have constraints. The slots that the `ItemToggleSlot`s are referencing should have appropriate constraints for the `ItemToggleSlot`.

## Use Cases

### Player Inventory

![Inventory Demo](img/inventory.png)

In all cases, the player's inventory is made up of item slots. There are multiple types of inventory that can accommodate different use-cases such as expandable inventories that create item slots as necessary.

### Player Equipment

![Equipment Demo](img/equipment.png)

The player's equipment is also represented by item slots. Each slot in the player's equipment has its own unique **slot behaviour** that activates the behaviour of the item that is contained within the slot. These slots may also have a unique set of **slot constraints** that limit the type of items that are allowed to be contained in them.

For example, the "Mainhand Weapon" slot contains:

- A constraint that limits the slot to only containing "One-Handed" or "Two-Handed" weapons.
- A behaviour that activates the "equipped" state of the item contained within it.

With these constraints and behaviours combined, you can create a variety of behaviours for player equipment.

### Equipment Storage or Equipment Selecting

Some games allow equipment to be stored inside the same location as where it is equipped, whereas other games allow items to be flagged as the items that are currently equipped whilst keeping them within the player's inventory. This can be achieved using different types of item slots; `ItemSelectSlot` and `ItemStorageSlot`

When `ItemSelectSlot`s are used to select an item to equip it, make sure that all `ItemSelectSlot`s use the same group identifier. This will ensure that no item is selected by multiple slots within the group.

When you want to select activatable items on a Hotbar, don't use `ItemSelectSlot` groupings. This will allow a single item to be referenced multiple times on the Hotbar.

Both `ItemSelectSlot` and `ItemStorageSlot` can have **slot constraints** limiting the items that can be selected/contained and **slot behaviours** that apply effects to the items whilst selected/contained.