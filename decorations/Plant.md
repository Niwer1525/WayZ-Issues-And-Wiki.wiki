# 🪴Plant

**Plants** are plants-like blocks that can be placed in the world. They can be placed onto slabs.

However, in the official Content-Packs we're no longer using theses blocks, preferring to override vanilla plants models and textures instead.

---

### 📂 Folder Structure
.minecraft/ <br>
├── content-pack/ <br>
&ensp;└── blocks/ <br>
&ensp;&ensp;└── `plants`/ <br>
&ensp;&ensp;&ensp;└── `your_plant_name.json` <br>
&ensp;└── assets/ <br>
&ensp;&ensp;└── niwer_engine/ <br>
&ensp;&ensp;&ensp;└── textures/ <br>
&ensp;&ensp;&ensp;&ensp;└── block/ <br>
&ensp;&ensp;&ensp;&ensp;&ensp;└── `your_texture.png` <br>

---

### 🧾 Example JSON

```json
{
  "texturePath": "your_texture",
  "modelParent": "tinted_cross",
  "damages": 0.5,
  "slowerWhenWalkThrough": false,
  "isDoublePlant": true,
  "isAquaPlant": true,
  "sourceType": "NEUTRAL",
}
```

---

## ⚙️ Available Parameters

* **texturePath** : `String` — Defines the textures used by the block.
  It's the texture path in the format `modid:path`. You don't have to specify the entire path because plants textures are in the assets/`modid`/textures/block/ folder by default.

* **modelParent** : `String` — Defines the parent JSON model of the block.

* **damages** : `Float` — The amount of damage dealt by the block when used as a weapon.

* **slowerWhenWalkThrough** : If `true`, players and entities will move slower when passing through the block (Like cobweb but not that slower).

* **isDoublePlant** : If `true`, the block will be treated as a double plant (like tall grass).

* **isAquaPlant** : If `true`, the block will be treated as an aquatic plant (like kelp) and will be placeable underwater.

* **sourceType** : Defines how the block affects nearby players.
  Can be:

  * `NEUTRAL` — No effect.
  * `COOL` — Cools the player.
  * `HEAT` — Heats the player.

---

## 🖼️ Textures
With basic blocks you can define different textures for each face of the block.
```json
{
  "texturePath": {
    "default": "your_texture", // Used for all faces if specific faces aren't defined
    "north": "minecraft:stone",
    "south": "minecraft:dirt"
  }
}
```

---