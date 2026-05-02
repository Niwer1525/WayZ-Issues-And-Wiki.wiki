# 👖 Clothing

**Clothing** items are wearable items that players can equip to customize their character's appearance. These items can include shirts, pants, hats, and other accessories.

---

### 📂 Folder Structure
.minecraft/ <br>
├── content-pack/ <br>
&ensp;└── items/ <br>
&ensp;&ensp;└── clothings/ <br>
&ensp;&ensp;&ensp;└── `your_clothing_item.json` <br>

---

### 🧾 Example JSON

```json
{
	"clothingType": "VEST",
	"inventoryVolume": {
		"x": 2,
		"y": 2
	},
	"storage": {
		"x": 3,
		"y": 2
	},
	"maxArmorDamages": 12,
	"damageMultiplier": 3.0,   
    "displayNames": {
        "en": "Your Clothing Item",
        "fr": "Votre Objet Vêtement"
    }
}
```

---

## ⚙️ Available Parameters

* **clothingType** : `EnumClothingType` — Defines the type of clothing (e.g., `HELMET`, `CHEST`, `PANT`, `SHOES`, `MASK`, `BACKPACK`, `PARACHUTE`, `VEST`, `GLOVE`, `BELT`).

* **maxArmorDamages** : `Integer` — Durability of the clothing item in terms of how much damage it can absorb before breaking.

* **damageReductionModifier** : `Float` — A multiplier that affects how much damage is reduced when the player is hit while wearing this clothing item.

* **temperatureSourceType** : `SourceType` — Defines how the clothing item affects the player's temperature (e.g., `NEUTRAL`, `COOL`, `HEAT`).

* **maskHUD** : `EnumMASKType` — Type of HUD displayed when wearing a mask (e.g., `NONE`, `SMALL` (NVG Goggles), `MEDIUM` (NVG Goggles), `LARGE` (NVG Goggles), `GAS_MASK`).

* **nightVisionType** : `Integer` — Night vision color variant. `0` for none, `1` for gray, `2` for blue, `3` for green.

* **textureVariant** : `String` — Variant of the texture to use for the clothing item.
  Exemple: `"cap_camo"`, `"cap_black"`.

* **modelVariant** : `String` — Variant of the 3D model to use for the clothing item.
  Exemple: `"cap_camo"`, `"cap_black"`. This property is useful only if the variant has a different 3D model (Generally due to UV mapping).

---

## 🖼️ Textures
Basic items textures are always located in the `assets/niwer_engine/textures/item/clothings/your_clothing_item.png` folder of your content pack.

---

_Continue to the next section: [create grenades](./grenades.md)_