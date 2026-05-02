# 🧱 Basic Blocks

**Basic blocks** are *vanilla-like* blocks that support multiple variants, including:
**block**, **stairs**, **slabs**, **fences**, plus two additional variants — **vertical slabs** and **vertical stairs**.

You can freely define their texture and properties using a simple JSON configuration.

---

### 📂 Folder Structure
.minecraft/ <br>
├── content-pack/ <br>
&ensp;└── blocks/ <br>
&ensp;&ensp;└── `basic`/ <br>
&ensp;&ensp;&ensp;└── `your_block_name.json` <br>
&ensp;└── assets/ <br>
&ensp;&ensp;└── niwer_engine/ <br>
&ensp;&ensp;&ensp;└── textures/ <br>
&ensp;&ensp;&ensp;&ensp;└── block/ <br>
&ensp;&ensp;&ensp;&ensp;&ensp;└── `your_texture.png` <br>

---

### 🧾 Example JSON

```json
{
  "texturePath": {
    "default": "your_texture"
  },
  "material": "rock",
  "soundType": "stone",
  "soundPhysicReflectivity": 0.5,
  "light": 0,
  "durability": 0.0,

  "isOrientable": false,

  "hasBlock": true,
  "hasStairs": true,
  "hasSlabs": true,
  "hasSideSlabs": true,
  "hasFences": true,
  "unbreakable": true
}
```

---

## ⚙️ Available Parameters

* **texturePath** : `Map<String, String>` — Defines the textures used by the block.
  The **key** is an internal name (used in-game), and the **value** is the texture path in the format `modid:path`. You don't have to specify the entire path because blocks textures are in the assets/`modid`/textures/block/ folder by default.

* **material** : The physical material of the block.
  Used to determine certain default properties such as durability and sound behavior.

* **soundType** : The sound category of the block.
  Example: setting it to `"WOOD"` makes the block sound like wooden planks.

* **unbreakable** : If `true`, the block cannot be broken in survival mode.

* **light** : The light level emitted by the block, from `0` (none) to `15` (maximum).

* **soundPhysicReflectivity** : Determines how much sound is reflected by the block.
  Default is `-1` (inherits from the material). A higher value means **less sound absorption**.

* **sourceType** : Defines how the block affects nearby players.
  Can be:

  * `NEUTRAL` — No effect.
  * `COOL` — Cools the player.
  * `HEAT` — Heats the player.

* **hasBlock** : If `true`, creates a standard block variant using the defined configuration.

* **hasStairs** : If `true`, generates a **stairs** variant.

* **hasSlabs** : If `true`, generates a **slab** variant.

* **hasSideSlabs** : If `true`, generates a **vertical slab** variant.

* **hasSideStairs** : If `true`, generates a **vertical stairs** variant.

* **hasFences** : If `true`, generates a **fence** variant.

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

_Continue to the next section: [create a prop](./props.md)_
