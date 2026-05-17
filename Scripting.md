# Scripting
The engine allows you to create JavaScript based script files. This allows you to create more complexe features.
For example you may want to print a message in the tchat when a player right-click on one of your blocks.

Keep in mind this part of your Wiki will only explain our own things **NOT** the basics of programming and/or JavaScript.

_Note : We're selling a few official scripts on our shop._

---

### 📂 Folder Structure
.minecraft/ <br>
├── content-pack/ <br>
&ensp;└── misc/ <br>
&ensp;&ensp;└── scripts/ <br>
&ensp;&ensp;&ensp;└── `a_script.js` <br>

---
### Were to start
You may have already used a code editor for the rest of your content-pack.
If you didn't had one : **[Visual Studio Code (VSCode)](https://code.visualstudio.com/)** is the way to go since it's lightweight, powerful, and provides native JavaScript support.

### Dumping to TS
We allow generating typescript definition files to make your life easier when coding.
First of all you need to "dump" the game to `ts.d` files, you can do that via the wheel menu :
<img width="1012" height="871" alt="image" src="https://github.com/user-attachments/assets/5829ffb1-1abb-4c0d-a75e-cfb534b34a40" />

Then you will have to open the `content-packs` (NOT YOUR PACK FOLDER) folder into vscode.


---

### Logging
Logging can be very useful for debugging. In scripts you can call `console` to print messages.
```javascript
console.log("My message") // Print a standard message

console.warn("Attention if you see this, then you may check this URL") // Print a warning

console.error("Oups, that should have never happened !")
```

### Pack Data
You can get various informations from the `pack` global variables. Keep in mind this will allow you to get informations from the ****current content-pack****.
```javascript
var packName = pack.getPackName()

var packFile = pack.getPackFile()

var isZip = pack.isZipPack()

var itemProps = pack.getObject("my_props") // This allows you to get an object (item, props, vehicle, etc) from your pack. Keep in mind this is not the common way to do things with your objects. We still recommend using events.

var itemPropsData = pack.getObjectType("my_props") // This allows you to get the JSON informations from your objects.

var allObjects = pack.getObjects()

var allObjectsData = pack.getObjectTypes()
```