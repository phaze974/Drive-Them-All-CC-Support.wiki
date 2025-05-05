Here are answers to the most frequently asked questions about the **Drive Them All – CC** addon.

---

## 📑 Quick Access

- [1️⃣ I installed the addon but nothing shows up](#1️⃣-i-installed-the-addon-but-nothing-shows-up)
- [2️⃣ The DTA CC panel is empty](#2️⃣-the-dta-cc-panel-is-empty)
- [3️⃣ Can one Control or Color drive multiple properties?](#3️⃣-can-one-control-or-color-drive-multiple-properties)
- [4️⃣ What’s the difference between “Remove Driver” and “Remove Control/Color”?](#4️⃣-whats-the-difference-between-remove-driver-and-remove-controlcolor)
- [5️⃣ Can I rename elements?](#5️⃣-can-i-rename-elements)
- [6️⃣ My driver doesn’t show up in the Graph Editor — what now?](#6️⃣-my-driver-doesnt-show-up-in-the-graph-editor--what-now)
- [7️⃣ Does the addon work with nodes, the Compositor, etc.?](#7️⃣-does-the-addon-work-with-nodes-the-compositor-etc)
- [8️⃣ Can I edit a Control after creating it?](#8️⃣-can-i-edit-a-control-after-creating-it)
- [9️⃣ Where are the addon properties stored in Blender?](#9️⃣-where-are-the-addon-properties-stored-in-blender)
- [🔟 Is there a button to reset everything?](#🔟-is-there-a-button-to-reset-everything)

---

### 1️⃣ I installed the addon but nothing shows up. What should I do?

Make sure the addon is enabled in **Edit > Preferences > Add-ons**.  
Depending on your version of Blender:

- On **Blender 3.6+**: use the classic **Install...** button  
- On **Blender 4.0+**: click the dropdown arrow ➡️ and choose **Install from Disk...**

Once installed, the **DTA CC** tab will appear in the Sidebar (`N`) in all compatible editors.

---

### 2️⃣ The DTA CC panel is empty

You need to **create a Team** first. Once the Team is created, you’ll be able to add Controls and Colors inside it.

If the panel is completely blank, try uninstalling the addon, restarting Blender, and reinstalling it.  
Still not working? Please report it on the [Issues page](https://github.com/Phaze974/Drive-Them-All-CC-Support/issues).

---

### 3️⃣ Can one Control or Color drive multiple properties?

Yes! You can apply multiple drivers from a single Control or Color to different properties.  
All targets will follow the same source value.

---

### 4️⃣ What’s the difference between “Remove Driver” and “Remove Control/Color”?

- **Remove Driver**: only deletes the driver/keyframe links, the Control/Color remains.  
  ⚠️ This action removes **all drivers** linked to that source.  
  If it was a mistake, use `Undo` (`Ctrl+Z`) to restore them.  
  *Note: In this v1.0, it's not yet possible to remove a single driver from a group. If you only need to remove the last one, just Undo.*

- **Remove Control/Color**: deletes the element and all its linked drivers and keyframes.

- **Remove Team**: deletes the entire group, including all Controls, Colors, and their drivers.

---

### 5️⃣ Can I rename elements?

Yes! You can rename any **Team**, **Control**, or **Color** using the ✏️ icon.  
You can also assign a custom **badge color** to each Team for easier identification.

---

### 6️⃣ My driver doesn’t show up in the Graph Editor — what now?

That can happen if no keyframes exist or if the property wasn’t linked correctly. Check the following:

- Is the property actually drivable?  
- Did you click **Apply Driver**?  
- Try reapplying the driver a second time.  
- Check if drivers are hidden in the Graph Editor:  
  Go to **More Features > Animation > Scene Keys**, or try **View > Show Hidden**.

---

### 7️⃣ Does the addon work with nodes, the Compositor, etc.?

Yes! The addon works in:

- **3D Viewport**
- **Shader Editor**
- **Compositor**
- **Geometry Nodes**
- **Whole Blender UI**

If the property is **drivable**, then yes — you can catch it and drive it!

---

### 8️⃣ Can I edit a Control after creating it?

Yes! Click ⚙️ **Edit Control** to adjust:

- Type  
- Subtype  
- Default value  
- Min/Max range  

You can modify all of this without breaking any existing drivers.

⚠️ However: in this version 1.0, avoid switching a **driven Control** to an **incompatible type**.

**Allowed:**
- `Float` ↔ `Integer` ✅  

**Incompatible:**
- `Vector` ✖ with any other type  
- `Boolean` ✖ with any other type  

If the Control is **not yet driven**, you can change its type freely.

---

### 9️⃣ Where are the addon properties stored in Blender?

All values are stored at the **scene level** (`bpy.context.scene`) once they are driven or keyframed.  
This makes them visible in the Graph Editor, even with no object selected.

If a property is not driven, its value will only be visible and editable in the **DriveDex** (N-panel).

---

### 🔟 Is there a button to reset everything?

Yes. In the **More Features** panel, click **Reset All** to delete all Teams, Controls, Colors, and their drivers/keyframes.  
ℹ️ If you change your mind, try `Undo` (`Ctrl+Z`) right after using Reset All to restore everything.

---

Still have questions? You can always contact me via the [Issues tab](https://github.com/Phaze974/Drive-Them-All-CC-Support/issues).
Dont' know how to use it ? ➡️ [🐞 Bug Report Guide](../wiki/🐞-Bug-Reporting-Guide)
