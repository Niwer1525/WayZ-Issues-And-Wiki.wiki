# 🛒 Basic Item

**Basic items** are simple items that can be defined using a straightforward JSON configuration.
They can be used as ingredients in crafting recipes, traded with NPCs, or included in loot tables.
They don't have complex behaviors but are essential for various gameplay mechanics.

---

### 📂 Folder Structure
.minecraft/ <br>
├── content-pack/ <br>
&ensp;└── items/ <br>
&ensp;&ensp;└── `basic`/ <br>
&ensp;&ensp;&ensp;└── `your_basic_item.json` <br>
&ensp;└── assets/ <br>
&ensp;&ensp;└── wayz/ <br>
&ensp;&ensp;&ensp;└── textures/ <br>
&ensp;&ensp;&ensp;&ensp;└── item/ <br>
&ensp;&ensp;&ensp;&ensp;&ensp;└── `your_basic_item.png` <br>

---

### 🧾 Examples JSON

```json
{
	"maxStackSize": 64,
	"categories": { "medicines": true }, // This are the sub categories the item belongs to (The boolean is deprecated and has no effect)
	"displayNames": { // Language Localization
		"en": "Your Basic Item",
		"fr": "Votre Objet Basique"
	},
	"storageType": "FUEL",
	"containerCapacityUnit": "L",
	"storageCapacity": 20 // Will be able to store 20 liters of fuel
}
```

```json
{
	"maxStackSize": 1,
	"displayNames": {
		"en": "Talkie Walkie",
		"fr": "Talkie Walkie"
	},
	"inventoryVolume": {
		"x": 1,
		"y": 2
	},
	"itemType": "TALKIE_WALKIE"
}
```
---

## ⚙️ Available Parameters

* **maxStackSize** : `Integer` — Defines the maximum stack size for this item.

* **itemType** : `EnumItemType` — Defines the behaviour of the item
  Can be:
  * `DEFAULT` — No custom/complex behaviour
  * `TALKIE_WALKIE` — Will behave as a talkie walkie in which you can talk (with your voice !)
  * `CONTROL_TABLET` — Will behave as a tablet for controlling drones

* **storageType** : `EnumStorageType` — Defines the type of liquid stored (And can be electricity, for energy cells)
  Can be:
  * `NONE` — No storage.
  * `WATER` — Stores water
  * `FUEL` — Stores fuel
  * `ELECTRIC` — Stores electricity (E.G : energy cell)
* **containerCapacityUnit** : `EnumContainerCapacityUnit` — Defines which unit your item will work with.
  Can be:
  * `mL`
  * `cL`
  * `dL`
  * `L
* **storageCapacity** : `Integer` — The storage capacity of your item. (In your previously defined unit.)

---

## 🖼️ Textures
Basic items textures are always located in the `assets/wayz/textures/item/your_basic_item.png` folder of your content pack.

---

_Continue to the next section: [create food and drinks](./food-and-drinks.md)_