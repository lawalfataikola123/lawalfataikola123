# Game Design Document: Bushido Jungle: Metal Onslaught

## 1. Project Overview
*   **Title:** Bushido Jungle: Metal Onslaught
*   **Genre:** 2D Side-Scrolling Action/Shooter (Run-and-Gun)
*   **Platform:** PC / Console (Retro-Digital Distribution)
*   **Target Audience:** Fans of classic arcade shooters (*Metal Slug*, *Contra*) and pixel-art enthusiasts.
*   **Core Concept:** A high-octane military shooter set in a mystical Japanese jungle, blending modern ballistics with ancient samurai aesthetics and boss encounters.

---

## 2. Visual Style & Aesthetics
*   **Art Style:** 16-bit "Neo-Geo" style pixel art.
*   **Resolution:** Native 320x240 (4:3) or 480x270 (16:9) to maintain chunky, expressive pixels.
*   **Color Palette:**
    *   **Primary:** Vibrant jungle greens (Emerald, Moss, Lime).
    *   **Secondary:** Earthy browns (Sienna, Umber) and Stone grays.
    *   **Atmospheric:** Dramatic sunset/sunrise gradients (Deep Oranges, Purples, Golds).
*   **Dynamic Lighting:**
    *   **Canopy Dapple:** Moving alpha-masks to simulate sunlight filtering through leaves.
    *   **Combat Illumination:** Muzzle flashes and explosions provide a 2-3 frame radius of light that affects the sprite colors of the environment and characters.
*   **Parallax Scrolling (4 Layers):**
    1.  **Background 4 (Distant):** Mist-shrouded mountains and sun/moon (0.05x scroll speed).
    2.  **Background 3 (Mid-distance):** Dense canopy silhouettes and ancient torii gates (0.2x scroll speed).
    3.  **Background 2 (Near-distance):** Mid-ground vegetation, palms, and vine-covered ruins (0.5x scroll speed).
    4.  **Layer 1 (Gameplay):** The interaction layer (1.0x scroll speed).
    5.  **Foreground:** Out-of-focus leaves and branches passing close to the camera (1.5x scroll speed).

---

## 3. Character Design & Animation
*   **Protagonist: Sergeant "Kai" Nakamura**
    *   **Visuals:** Military fatigues, tactical vest, and a distinctive red hachimaki (headband).
*   **Animation Requirements (60fps targets):**
    *   **Running:** 8-frame loop with weight-driven leg movement and arm swing.
    *   **Jumping:** 6-frame arc (Anticipation, Rise, Apex, Fall, Landing, Recovery).
    *   **Shooting Poses:** 4 frames per direction (Straight, Diagonal Up, Up, Diagonal Down, Down in air).
    *   **Weapon Handling:** Unique recoil frames (protagonist jolts back slightly) and muzzle flash sprite overlays.
    *   **Idle:** 12-frame loop including heavy breathing, adjusting gear, and reacting to environmental rain/wind.

---

## 4. Gameplay Mechanics
*   **Movement:**
    *   Tight, responsive platforming.
    *   **Variable Jump:** Jump height is proportional to button hold duration (min: 32px, max: 96px).
*   **Weapon System:**
    *   **Assault Rifle (Default):** Constant fire, infinite ammo, balanced damage.
    *   **Heavy Machine Gun (HMG):** High fire rate, wide spray, limited ammo (200 rounds).
    *   **Rocket Launcher:** Slow projectile, massive splash damage, destroys armor.
    *   **Flamethrower:** Short-range "cone" of fire, pierces multiple enemies, sets vegetation ablaze.
*   **Destructible Environment:**
    *   **Wooden Crates:** Break into splinters, drop power-ups/ammo.
    *   **Stone Pillars:** Can be chipped and eventually toppled to crush enemies.
    *   **Vegetation Barriers:** Thick vines that must be shot or burnt to pass.
    *   **Rope Bridges:** Shooting the supports drops the bridge and any entities on it into the abyss.
*   **Power-up System:**
    *   **Weapon Crates:** Marked with letters (H, R, F).
    *   **Onigiri/Rations:** Health restoration.
    *   **Spirit Scroll:** Temporary "Bushido Mode" (Double damage and speed).

---

## 5. Enemy & Boss Design
### Standard Enemies
*   **Camouflaged Snipers:** Hide in tree layers; only visible by a 1-frame scope glint before firing.
*   **Machete Grunts:** Fast-moving melee soldiers that jump between platforms to flank the player.
*   **Armored Vehicles:** Half-tracks with mounted guns that require explosives to pierce.

### The Three Samurai Bosses
1.  **The Forest Ronin (Level 2):**
    *   **Phase 1:** High-speed ground dashes and vertical slashes.
    *   **Phase 2:** "Blink" teleportation; creates three decoys that the player must distinguish.
    *   **Phase 3:** Sword Beams; Ronin fires crescent-shaped projectiles that track the player's height.
2.  **The Armored Shogun (Level 4):**
    *   **Phase 1:** Mounted on a mechanical steam-powered horse; charging attacks.
    *   **Phase 2:** Dismounts; uses a heavy naginata for screen-filling sweeps and a tower shield for defense.
    *   **Phase 3:** Overclocks armor; releases steam clouds (obscures vision) and fires mortar shells from shoulder cannons.
3.  **The Shadow Ninja (Level 6):**
    *   **Phase 1:** Clings to ceilings and background elements; fires rapid-fire throwing stars.
    *   **Phase 2:** Stealth Mechanics; becomes semi-transparent and moves through the floor.
    *   **Phase 3:** "Hundred Kunai" barrage; screen-filling bullet-hell style attack ending in a dual-blade dash.

---

## 6. Level Design
*   **6-Level Progression:**
    1.  **Jungle Outskirts:** Tutorial level; bright sunlight, basic soldiers.
    2.  **Bamboo Thicket:** Vertical navigation through tall bamboo; introduces snipers and Forest Ronin.
    3.  **River Crossing:** Moving raft section with aquatic hazards and falling logs.
    4.  **Mechanical Fort:** Industrial jungle hybrid; heavy armor enemies and Armored Shogun.
    5.  **Ancient Canopy:** High-altitude platforming on massive branches; quicksand pits below.
    6.  **The Shadow Temple:** Dark, trap-filled ruins leading to the final confrontation with the Shadow Ninja.
*   **Secrets:** Hidden "Shinobi Rooms" behind destructible walls containing gold icons for high scores and weapon caches.

---

## 7. Audio-Visual Effects
*   **Screen Shake:**
    *   **Minor:** Assault rifle fire, small crate destruction.
    *   **Major:** Rocket impact, Boss phase transitions, falling logs.
*   **Particles:**
    *   **Gunfire:** Ejected brass casings (physics-enabled), muzzle smoke.
    *   **Destruction:** Wood splinters, stone dust, leaf debris when shooting trees.
*   **UI Design:**
    *   **Style:** Stylized "War-torn" pixel font.
    *   **HUD:** Health bar (Bamboo segment style), Ammo counter with weapon icon, and "Zen" meter for power-ups.

---

## 8. Technical Specifications & Implementation Priorities
*   **Engine Recommendation:** Godot (Tilemap system) or Unity (2D Toolkit).
*   **Physics:** Custom AABB collision for precise platforming.
*   **Priority 1: Core Loop:** Implement variable jump and basic shooting mechanics (The "Feel").
*   **Priority 2: Enemy AI:** Basic patrol, seek, and shoot behaviors.
*   **Priority 3: Boss State Machines:** Modular design to handle phase transitions.
*   **Priority 4: Aesthetics:** Parallax layers and lighting shaders.
