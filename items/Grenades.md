# 🔥 Grenades

**Grenades** are throwable explosive and flammable devices that can be used to damage enemies or destroy obstacles in the game world.
There's a variety of grenade types, each with unique effects and behaviors.

---

### 📂 Folder Structure
.minecraft/ <br>
├── content-pack/ <br>
&ensp;└── items/ <br>
&ensp;&ensp;└── `grenades`/ <br>
&ensp;&ensp;&ensp;└── `your_grenade_item.json` <br>
&ensp;└── assets/ <br>
&ensp;&ensp;└── niwer_engine/ <br>
&ensp;&ensp;&ensp;└── textures/ <br>
&ensp;&ensp;&ensp;&ensp;└── item/ <br>
&ensp;&ensp;&ensp;&ensp;&ensp;└── grenades/ <br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;└── `your_grenade_item.png` <br>

---

### 🧾 Example JSON

```json
{
	"inventoryVolume": {
		"x": 1,
		"y": 2
	},
	"grenadeType": "STUN",
	"damageWorld": true,
	"fuseTime": 5.2,
	"throwerStrenght": 1,
	"maxStackSize": 1,
    "texturesPaths": {
		"base": {
			"path": "models/items/grenades/your_grenade_item/base",
			"meshesNames": [ "base" ]
        },
        "cloth": {
            "path": "models/items/grenades/your_grenade_item/cloth",
            "meshesNames": [ "spoon" ]
        }
	},
	"translation" : [
        {
            "x": 0,
            "y": 0.5,
            "z": 0
	    }
    ],
	"scale" : [
        {
			"type": "ENTITY",
            "x": 0.26,
            "y": 0.26,
            "z": 0.26
	    }
    ],
	"displayNames": {
		"en": "Your Grenade",
		"fr": "Votre Grenade"
	}
}
```

---

## ⚙️ Available Parameters

* **maxStackSize** : `Integer` — The maximum number of grenades that can be stacked in a single inventory slot.

* **grenadeType** : `GrenadesEnumType` — Defines the type of grenade (e.g., `STUN`, `SMOKE`, `FRAG`, `FIRE`, `GAS`).

* **explodeOnImpact** : `Boolean` — If true, the grenade will explode upon impact with a surface or entity.

* **damageWorld** : `Boolean` — If true, the grenade's explosion will cause damage to the game world (e.g., destroying blocks).

* **rangeToAffect** : `Float` — The radius within which the grenade's effects will apply upon explosion.

* **fuseTime** : `Float` — The time in seconds before the grenade explodes after being thrown.

* **throwerStrength** : `Float` — A multiplier affecting how far the grenade is thrown.

* **explosionPower** : `Float` — The strength of the explosion caused by the grenade.

* **throwerVulnerable** : `Boolean` — If true, the player who throws the grenade can be affected by its explosion.

---

## 🖼️ Textures
Grenade items textures are always located in the `assets/niwer_engine/textures/item/grenades/your_grenade_item.png` folder of your content pack.

---

_Continue to the next section: [create melee](./melee.md)_