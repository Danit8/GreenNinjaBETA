# Top-Down RPG Systems

**Personal Project – Systems Only, No Game Loop**  
*Engine: Unity (C#) | Platforms: Windows*

A collection of decoupled RPG systems built in Unity to demonstrate modular gameplay architecture. No complete game loop — focused on reusable, plug-and-play systems.

---

## Systems Included

### 🧑 NPC System
- Quest givers, vendors, and dialogue interactions
- Built using Unity UI and C# events

### 📈 Leveling System
- Assignable stat points (Strength, Agility, Intelligence, etc.)
- Stats affect character attributes dynamically

### ❓ Quest System
- Acquire, track, and complete objectives
- Reward distribution: XP, items, and currency

### 🛒 Shop System
- Buy and sell items using in-game currency
- Fully functional trading interface

### 🎒 Inventory System
- Item stacking and category filtering
- Equipment slots with drag-and-drop functionality

### ⚔️ Item & Equipment System
- Weapons, items, and equipment defined via Scriptable Objects
- Stats and behavior defined entirely in assets
- Rapid content creation — no code changes required

---

## Architecture

- **Decoupled, modular design** – systems communicate via events
- **No hard dependencies** between systems
- **Plug-and-play** – systems can be added or removed independently

---

## Tech Stack

| Technology | Use |
|------------|-----|
| Unity Engine | Runtime environment |
| C# | Core scripting |
| Scriptable Objects | Data-driven item/equipment definitions |
| Unity UI | All user interfaces |
| C# Events | System communication |

---

## Getting Started

1. Clone the repository
2. Open the project in Unity (2021.3 or newer)
3. Import any system prefab or script into your scene
4. Systems function independently — use what you need

```bash
git clone https://github.com/yourusername/topdown-rpg-systems.git
