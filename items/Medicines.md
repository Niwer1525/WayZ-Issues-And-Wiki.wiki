# 💉Medicines

**Medicines** are special items that can be used to heal or provide other beneficial effects to the player such as giving blood, repairing their legs.
They can be crafted using various ingredients and may have unique properties based on their composition.

---

### 📂 Folder Structure
.minecraft/ <br>
├── content-pack/ <br>
&ensp;└── items/ <br>
&ensp;&ensp;└── `medicines`/ <br>
&ensp;&ensp;&ensp;└── `your_medic_item.json` <br>
&ensp;└── assets/ <br>
&ensp;&ensp;└── niwer_engine/ <br>
&ensp;&ensp;&ensp;└── textures/ <br>
&ensp;&ensp;&ensp;&ensp;└── item/ <br>
&ensp;&ensp;&ensp;&ensp;&ensp;└── `your_medic_item.png` // Or the specified texturePath <br>

---

### 🧾 Example JSON

```json
{
	"inventoryVolume": {
		"x": 1,
		"y": 2
	},
	"actionType": "BLOCK",
	"maxStackSize": 3,
	"heal": 6,
    "fixBrokenBone": true,
    "blood": 5,
	
    "sound": { // your_medic_item_use_1.ogg, your_medic_item_use_2.ogg, your_medic_item_use_3.ogg
		"name": "item.medicine.your_medic_item.use",
		"path": "items/medicine/your_medic_item",
		"volume": 1.0,
		"multiSound": 3,
		"category": "PLAYERS"
	},
	"displayNames": {
		"en": "Your Medic Item",
		"fr": "Votre Objet Médical"
	}
}
```

---

## ⚙️ Available Parameters

* **texturePath** : `String` — The texture used by the item.
  The value is the texture path in the format `modid:path` relative to the `assets/modid/textures/item` folder. If not set, the name of the item will be used (`niwer_engine:your_medic_item` — `assets/niwer_engine/textures/item/your_medic_item.png`).

* **maxStackSize** : `Integer` — Defines the maximum stack size for this item.

* **itemUseDuration** : `Integer` — The duration (in ticks) it takes to use the item.
  This affects how long the player must hold the use button to consume the item.

* **droppedItem** : `String` — The item ID (modid:item_name) of the item that will be added to the player's inventory when this item is consumed.
  This is useful for items that leave behind a container, like syringes.

* **HEAL** : `Integer` — The amount of health restored when the item is consumed.

* **blood** : `Integer` — The amount of blood restored when the item is consumed.
  Attention when this value is set, the item will be (when generated) have a random ingame blood type (A, AB, O, etc). The player will have to deal with blood type compatibility when using the item.

* **fixBrokenBone** : `Boolean` — Indicates if the item can fix broken bones (legs) when used.

* **actionType** : `String` — The type of animation played when the item is used.
  Possible values include `EAT`, `DRINK`, `NONE`, `BLOCK`, `BOW`, `SPEAR`, `CROSSBOW`.

* **removeDiseases** : `List<String>` — A list of disease IDs (disease_name) that will be removed from the player when this medicine is used.

* **potions** : `List<ItemPotion>` — A list of potion effects that will be applied to the player when this medicine is used.

* **sound** : `ContentPackSound` — The sound played when the item is used.

* **canRevive** : `Boolean` — Indicates if the item can be used to revive a downed player.

* **reviveChance** : `Float` — The chance (between `0.0` and `100.0`) of successfully reviving a downed player when the item is used.

* **droppedItemOnPerish** : `String` — The item ID (modid:item_name) of the item that will be added to the player's inventory when this item is consumed.
  This is useful for items that leave behind a container, like bottles or cans.

* **requireHandOpening** : `Boolean` — If `true`, the player must have their opposite hand free to use the item.
  This simulates the need to hold the item properly while consuming it.

* **itemToOpen** : `List<String>` - A list of item IDs (modid:item_name) that can be used to open this item.
  This is useful for items that require a tool or another item to access their contents. at least one of the specified items must be in the player's opposite hand in order to open the food or drink item.

### ItemPotion parameters
* **id** : `Integer` — The potion effect ID (should match an existing Minecraft potion effect).
* **time** : `Integer` — The duration of the potion effect in ticks.
* **amplifier** : `Integer` — The strength level of the potion effect (0 for level I, 1 for level II, etc.).

---

_Continue to the next section: [create clothing](./clothing.md)_