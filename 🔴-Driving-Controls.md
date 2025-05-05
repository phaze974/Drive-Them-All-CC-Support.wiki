Welcome to this complete example where a single project showcases multiple ways to use **Controls** from the DriveDex to drive different elements in Blender.

---

## 🎛️ DriveDex as the animation hub

The main object, a DriveDex, is **parented to an Empty**. Only the **location axes** are driven, and it acts as the base for driving the entire animation.\
🎬 *[GIF – DriveDex movement driven by axis controls]*

---

## 🔘 Simulated button presses

The DriveDex includes multiple **buttons**, each driven on the **Y axis** to simulate a press animation.\
🎬 *[GIF – Button press using Y axis]*

---

## 🧩 Flap (hinge) animation

A flap opens using a single **Bone** animated with a **rotation** on one axis. Perfect for mechanical or UI-like behavior.\
🎬 *[GIF – Flap opening via bone rotation]*

---

## 📊 Progress bar with Array modifier

A **progress bar** is created using an **Array modifier**. Since an Array can't show 0 instances, a **Shape Key** reveals the first element from 0 → 1, and the Array continues from there.

This setup is driven by an **Integer Control**, limited between `0` and `7`.\
🎬 *[GIF – Shape Key + Array driven by Integer]*

---

## 💡 Controlling material properties

You can also control **material settings**. For example, the **Glow** of an **Emission shader** is linked to a Control.\
🎬 *[GIF – Emission intensity controlled by a slider]*

---

## 📦 All controls, one place

All these Controls are driving **different objects**, yet everything is accessible from **one place** — the DriveDex panel.

No need to jump between tabs, properties, or switch between Object and Pose mode.

This example is just here to give you some ideas — the rest is up to your imagination!

---

## 💡 Bonus Tips

- 🌀 Move / Rotate / Scale multiple objects **simultaneously** on one or more axes → great for stylized motion!\
  🎬 *[GIF – Synchronized transformations]*
- 🎥 Animate your **camera** together with an object on a shared axis\
  🎬 *[GIF – Object and camera moving together]*
- 🕹️ Create a **Performance Team** using a **Boolean Control** to enable/disable modifiers (like Subdivision) across all objects\
  🎬 *[GIF – Global toggle for modifiers]*


- 🧠 \*I'm not an expert in Geometry Nodes, but I truly believe you can create amazing things with it using DriveDex Controls!\* &#x20;

  🎬 \*[GIF – Custom GN setup driven by Control]\*



---

I can’t wait to see what **you will build** with Drive Them All – CC!\
Feel free to **share your ideas and setups** — [📣 Community Tips & Projet](https://github.com/Phaze974/Drive-Them-All-CC-Support/issues) “”

Want more power and flexibility?  
Let’s dive into advanced tools like editing, cleanup, layout tweaks, and more:  
➡️ [⚙️ Advanced Features](../wiki/⚙️-Advanced-Features)