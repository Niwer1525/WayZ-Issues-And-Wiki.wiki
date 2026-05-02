# 📜 Loot tables

**Loot tables** define the items that can be obtained from various sources in the game, such as chests, mobs, or props. They are essential for creating a rewarding gameplay experience.

---

### 📂 Folder Structure
.minecraft/ <br>
├── content-pack/ <br>
&ensp;└── misc/ <br>
&ensp;&ensp;└── loot_tables/ <br>
&ensp;&ensp;&ensp;└── `your_loot_tables.json` <br>
&ensp;&ensp;&ensp;└── `another_loot_tables.json` <br>

---

### 🧾 Example JSON

```json
{
    "imports": [
        "another_loot_tables.json" // This allow to import loot tables from other files. So the table will be combined with the current one.
    ],
    "loot": [
        {
            "item": { "name": "monster" },
            "chance": 10,
            "minQuantity": 1,
            "maxQuantity": 2,
            "allowNBT": true
        },
        {
            "item": { "name": "lemon" },
            "chance": 12,
            "minQuantity": 1,
            "maxQuantity": 2,
            "allowNBT": true
        }
    ]
}
```

---

## ⚙️ Available Parameters

* **imports** : `List<String>` — Defines the loot tables to import and combine with the current one.

* **timeBeforeRegen** : `Integer` — Time in `ticks` before the loot table can regenerate its items. E.G : (20 * 60) * 25 for 25 minutes.

* **loot** : `List<TableEntry>` — Defines the items that can be obtained from this loot table.

### TableEntry parameters
* **item** : `ItemStack` — The item that can be obtained.
* **chance** : `Integer` — The chance (in percent) of obtaining this item.
* **minQuantity** : `Integer` — The minimum quantity of the item that can be obtained.
* **maxQuantity** : `Integer` — The maximum quantity of the item that can be obtained.
* **allowNBT** : `Boolean` — If `true`, allows the item to have custom NBT data.

### ItemStack parameters
* **name** : `String` — The name of the item (should match an existing item in the game as `modid:item_name`). E.G : "lemon", "niwer_engine:monster", "minecraft:apple".
* **count** : `Integer` — The quantity of the item (must be greater than 0).
* **and** : `ItemStack` — An additional ItemStack to combine with this one.

---

_Continue to the next section: [create a Non Player Character (NPC)](./npc.md)_