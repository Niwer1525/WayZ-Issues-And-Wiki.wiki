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

### 🧾 Example JSON

```json
{
	"maxStackSize": 64,
	"categories": { "medicines": true }, // This are the sub categories the item belongs to (The boolean is deprecated and has no effect)
	"displayNames": { // Language Localization
		"en": "Your Basic Item",
		"fr": "Votre Objet Basique"
	}
}
```

---

## ⚙️ Available Parameters

* **maxStackSize** : `Integer` — Defines the maximum stack size for this item.

---

## 🖼️ Textures
Basic items textures are always located in the `assets/wayz/textures/item/your_basic_item.png` folder of your content pack.

---

_Continue to the next section: [create food and drinks](./food-and-drinks.md)_