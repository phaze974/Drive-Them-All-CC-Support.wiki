## ❌ Common Problem

You often need to animate or control multiple properties across different objects or rigs —  
like buttons, bones, transforms, or modifiers — but managing them one by one becomes messy and inefficient.

Before: you had to create custom properties manually, dig through modifiers, or duplicate keyframes everywhere.  
It was hard to keep everything synced or tweak values quickly.

---

## ✅ With DTA-Controls

With **Drive Them All – Controls**, you can:

- 🎮 Create custom Controls (float, int, vector, boolean) right in the NPanel  
- 🧩 Organize them into Teams and label them clearly  
- 🔗 Link one Control to **multiple properties** across your scene  
- ⚡ Animate or update values from a single, centralized place

It’s the fastest way to keep your setups clean, synced, and easy to tweak — no more keyframe chaos!

<div align="center">
  <img src="https://github.com/user-attachments/assets/71fe4d08-dd59-4adc-b4fb-6c30fbad3f31" alt="DTA-CONTROLS UI">
</div>

---

### DriveDex as the animation hub

The main object, a DriveDex, is **parented to an Empty**. Only the **location axes** are driven, and it acts as the base for driving the entire animation.\

https://github.com/user-attachments/assets/7d623d0c-2501-4f0d-ab38-e9656d9ab7bf

---

### Simulated button presses

The DriveDex includes multiple **buttons**, each driven on the **Y axis** to simulate a press animation.\

https://github.com/user-attachments/assets/a567ee4d-5b04-439a-9d7b-9524857b330e

---

### Flap (hinge) animation

A flap opens using a single **Bone** animated with a **rotation** on one axis. Perfect for mechanical or UI-like behavior.\

https://github.com/user-attachments/assets/4ef3dc9e-26d5-4f81-a2f7-0e5a405feff8

---

### Progress bar with Array modifier

A **progress bar** is created using an **Array modifier**. Since an Array can't show 0 instances, a **Shape Key** reveals the first element from 0 → 1, and the Array continues from there.

This setup is driven by an **Integer Control**, limited between `0` and `10`.\

https://github.com/user-attachments/assets/cedc8c2d-0207-4bd6-a5f1-0c9e4bf04894

---

### Controlling material properties

You can also control **material settings**. For example, the **Glow** of an **Emission shader** is linked to a Control.\

https://github.com/user-attachments/assets/770a49fe-706e-443c-b30c-8cd885916ceb

### Control Shader Effects (Aging, Damage, etc.)

You can drive specific shader values like RIP, controlling the aging or tearing effect of a sticker material — all from a single Control.

https://github.com/user-attachments/assets/c42a06dd-973e-4d51-8fb1-197bb4385cbb

---

### All controls, one place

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


---

I can’t wait to see what **you will build** with Drive Them All – CC!\
Feel free to **share your ideas and setups** — [📣 Community Tips & Projet](https://github.com/Phaze974/Drive-Them-All-CC-Support/issues) “”

Want more power and flexibility?  
Let’s dive into advanced tools like editing, cleanup, layout tweaks, and more:  
➡️ [⚙️ Advanced Features](../wiki/⚙️-Advanced-Features)