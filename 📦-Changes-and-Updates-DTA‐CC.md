This page lists all the changes, fixes, and new features added to each version of **Drive Them All – CC**.

---

## 🟢 Version 1.1.0 – Item Ergonomics Boost (June 2025)

<details>
<summary>📝 Click to expand full changelog</summary>

### ✅ New Features
- Manual reordering of **Colors** and **Controls** (↑ / ↓)
- One-click duplication of any **Member** (Color or Control)
- New **"Release Team"** action: removes all Members from a Team without deleting the Team itself
- Driver support extended to **Geometry Nodes** in the Modifier Panel  
  _(Catch This Wild Property — now fully functional)_

---

### 🔧 Improvements
- Native icons replaced with custom ones for better visual consistency across the **DriveDex**
- Right-click menu updated: now shows **"Catch This Wild Property"** instead of "Control"
- All former "Items" are now consistently labeled as **"Members"** in the UI
- The **"More Features"** panel now includes two new toggle buttons:
  - **Duplicate Member**
  - **Reorder Member**  
  Allowing full control over visibility of related tools

---

### 💡 Technical Notes
- ✅ **Backward compatibility** fully ensured — previous `.blend` files remain functional
- 🔁 Any unknown badge is automatically replaced by the **default team badge**

---

## ⚠️ Known Issues (v1.1.0)

> The following issues were known in version 1.1.0 and have been addressed in v1.2.0:

- **🧩 Bug: Unable to drive already-driven Color/Value**  
  Attempting to add a driver to a property already driven would silently fail or do nothing.

- **🎛️ Bug: Context issues when driving Compositing values**  
  Driver application could fail or misbehave in the Compositing context due to incorrect evaluation context.

</details>

---

## 🟠 Version 1.0.0 – First Release (April 2025)

<details>
<summary>📝 Click to expand full changelog</summary>

### 🎮 🎨 Core Features
- Full **DriveDex system** (Controls & Colors)
- Create and manage Teams in the N-Panel
- Add Float, Integer, Vector, Boolean Controls
- Add dynamic Color Pickers
- Apply drivers to any property in 2 clicks

### ⚙️ UI Integration
- Support for:
  - 3D Viewport  
  - Shader Editor  
  - Compositor  
  - Geometry Nodes

### 🧠 Workflow Tools
- Catch Wild Color / Wild Control
- Apply / Remove Driver
- Rename Teams, Controls, Colors
- Team Badge Icons (custom colors)

### 🎛️ More Features Panel
- Toggle Graph Editor visibility (Scene Keys)
- Show/Hide internal Unique IDs
- Layout spacing adjustments
- Reset All

### 🔧 Stability & Behavior
- Full support for Blender 3.6+
- Tested on Blender 4.0 / 4.4
- Clean driver removal with no leftover keyframes

</details>

---
