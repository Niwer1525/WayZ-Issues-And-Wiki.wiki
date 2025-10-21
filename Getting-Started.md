# Getting Started

Before creating your first content pack, it’s important to understand the **Content Pack architecture**.

---

## 📂 Folder Structure

.minecraft/ # Or your launcher instance folder <br>
├── content-pack/ # Contains all your content packs (default ones or custom packs downloaded from the Internet/servers) <br>
└── assets-loader/ # Contains all auto-generated JSON files (e.g., sounds.json, langs_*.json, etc.)


---

## ⚙️ Useful In-Game Commands

### `/exportpack <non_zipped_pack_name> <asZipFile>`

**Arguments:**
- `<non_zipped_pack_name>` *(String)* — Automatically suggested based on the uncompressed folders inside the `content-pack` directory.  
  Choose the one you want to export and compress.
- `<asZipFile>` *(Boolean)* —  
  - `false`: Exports the pack as a `.content-pack` file.  
  - `true`: Exports it as a standard `.zip` file.

---

## 🗜️ Notes

- **`.content-pack` files** are simply `.zip` archives with a custom extension.
- Regardless of the format (`.zip` or `.content-pack`), all internal files are **protected** and **minified**:

  - JSON files are **minified**.  
  - `.obj` and `.anim` files are **converted to a custom binary format**.  
  - Image files (`.jpeg`, `.png`) are **converted to a protected format** based on **Google’s WebP**.

- **Excluded files:**  
  The following project/source files will **not** be included in the exported pack: .psd, .blend, .bbmodel, .rar, .zip, .dpo

---

## 🧪 Testing Your Pack

We **recommend keeping the game running** while developing your content pack.  
In most cases, you **don’t need to restart the game** — simply use the **Reload** button found in the **Creative Pie Menu (wheel)** to refresh your content and test your changes instantly.
![2025-10-19_17 11 53](https://github.com/user-attachments/assets/7f0d3f0a-f823-4a11-802e-0192f6f2bad3)

You can also open the game folder directly from the same pie menu :
![2025-10-19_17 11 57](https://github.com/user-attachments/assets/494e9baf-4307-4635-9ed4-02f65d0f3152)

---

*Now that you understand the basic structure, you’re ready to [create your first content pack](./creating-your-first-pack.md)!*