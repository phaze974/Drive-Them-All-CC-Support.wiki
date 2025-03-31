# ⚙️ Advanced Features – Drive Them All - CC

This section covers extra features and tools that go beyond the basics 🛠️ - including advanced operators and the More Features panel.  
Use them to better organize, edit, and manage your DriveDex setup.

---

## ⚙️ Edit Existing Controls

Every Control (Float, Int, Vector, Boolean) can be edited at any time after creation.

- Click the **⚙️ Edit Control** icon next to the control
- You can update:
  - Control type
  - Subtype (Slider, Factor, Angle, etc.)
  - Default value
  - Minimum and maximum range

Changes apply immediately without breaking any driver links.

---

## 🎯 Drive Multiple Targets

A single Color or Control can drive **multiple properties** simultaneously:

- After applying the first driver, repeat the process: **Catch This Wild Color/Control** on another property, then click **Apply Driver** again
- All target properties will now follow the same source

This is perfect for synchronizing values across materials, modifiers, object transforms, and more.

---

## ✏️  Rename Elements

Each Team, Color, and Control can be renamed. You can also:

- Customize your Team's **badge icon and color**
- Rename any Color or Control
- Use clear, descriptive names to keep things readable in both the N-Panel and Graph Editor

Ideal for complex setups that require clarity and structure.

---

## 🧹 Clean Up Safely

Drive Them All includes all the tools you need to safely remove elements:

- **Remove Driver** – deletes all associated drivers and keyframes, but keeps the Color/Control
- **Remove Color / Control** – deletes the element and its linked drivers/keyframes
- **Remove Team** – deletes the full group and all its contents
- **Reset All** *(from the More Features panel)* – clears the entire setup *(use with caution!)*

No orphan drivers, no leftover keyframes in the Graph Editor — clean and safe.

---

## 🧩 More Features Panel

DTA - CC stores drivers and keyframes directly at the **Scene level**. This means they will always be visible in the Timeline and Graph Editor — even when nothing is selected in the scene.

### 🎛️ Animation Tab

To manage this behavior:

- Go to **More Features > Animation**
- Use the **Scene Keys** toggle to show/hide all DTA-related drivers and keyframes in the timeline and graph editor

By default, driver paths appear in the Graph Editor with unique names like:

- `DTA_Color_XXX`
- `DTA_Control_XXX`

These internal IDs don’t always reflect the name you've assigned in the N-panel.\
To toggle visibility of these unique IDs next to your Control/Color name, use the **Unique ID** button.

### 📐 Layout Settings Tab

In larger projects with many Teams, Colors, or Controls, the UI can become cluttered.
To improve readability:

- Use the **Group Spacing** slider to increase space between Teams
- Use the **Item Spacing** slider to increase vertical spacing between Controls and Colors

These layout tweaks help keep everything visually clean and easy to navigate.

---

## 📌 Where Does It Work?

Drive Them All - CC works across several Blender editors:

- 3D Viewport
- Shader Editor
- Compositor
- Geometry Nodes

You can drive nearly any exposed property — though some Blender fields remain non-drivable by design.

This addon brings fast, intuitive methods to help streamline your workflow and improve productivity.

---

Ready to go further? Your DriveDex journey is just getting started! 🚀

