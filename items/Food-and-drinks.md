# 🍎 Food and Drink Items

**Food and drink items** are a specific category of basic items that provide nourishment and hydration to the player.
They can be consumed to restore hunger and thirst, and may have additional effects based on their properties.

---

### 📂 Folder Structure
.minecraft/ <br>
├── content-pack/ <br>
&ensp;└── items/ <br>
&ensp;&ensp;└── `foods`/ <br>
&ensp;&ensp;&ensp;└── `your_food_item.json` <br>
&ensp;└── assets/ <br>
&ensp;&ensp;└── niwer_engine/ <br>
&ensp;&ensp;&ensp;└── textures/ <br>
&ensp;&ensp;&ensp;&ensp;└── item/ <br>
&ensp;&ensp;&ensp;&ensp;&ensp;└── foods/ <br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;└── `your_food_item.png` <br>

---

### 🧾 Example JSON

```json
{
	"inventoryVolume": {
		"x": 1,
		"y": 1
	},
	"maxStackSize": 1,
	"itemUses": 1,
	"food": 6,
	"water": 6,
	"energyDrink": false,
	"actionAnimationType": "EAT",
	"soundType": "FOOD",
	"dayPeremption": 250,

	"displayNames": {
		"en": "Your Food Item",
		"fr": "Votre Objet Alimentaire"
	}
}
```

---

## ⚙️ Available Parameters

* **maxStackSize** : `Integer` — Defines the maximum stack size for this item.

* **itemUses** : `Integer` — The number of uses before the item is consumed.
  For consumable items like food or drinks, this indicates how many times the item can be eaten or drunk.

* **itemUseDuration** : `Integer` — The duration (in ticks) it takes to use the item.
  This affects how long the player must hold the use button to consume the item.

* **food** : `Integer` — The amount of hunger restored when the item is consumed.

* **water** : `Integer` — The amount of thirst restored when the item is consumed.

* **energyDrink** : `Boolean` — Indicates if the item is an energy drink.
  Energy drinks may provide additional effects like increased stamina or speed.

* **actionAnimationType** : `String` — The type of animation played when the item is used.
  Possible values include `EAT`, `DRINK`, `NONE`, `BLOCK`, `BOW`, `SPEAR`, `CROSSBOW`.

* **soundType** : `EnumFoodSoundType` — The sound category associated with the item when used.
  `WATER` or `FOOD`. This determines the sound effect played during consumption.

* **dayPeremption** : `Integer` — The number of in-game days before the item perishes.
  After this period, the item may spoil and become unusable.

* **droppedItem** : `String` — The item ID (modid:item_name) of the item that will be added to the player's inventory when this item is consumed.
  This is useful for items that leave behind a container, like bottles or cans.

* **requireHandOpening** : `Boolean` — If `true`, the player must have their opposite hand free to use the item.
  This simulates the need to hold the item properly while consuming it.

* **itemToOpen** : `List<String>` - A list of item IDs (modid:item_name) that can be used to open this item.
  This is useful for items that require a tool or another item to access their contents. at least one of the specified items must be in the player's opposite hand in order to open the food or drink item.

---

---

## 🖼️ Textures
Food and drinks textures are always located in the `assets/niwer_engine/textures/item/foods/your_food_item.png` folder of your content pack.

---

_Continue to the next section: [create medicines](./medicines.md)_