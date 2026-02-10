# Game Design Document: Jungle Bushido: Metal Echoes

## 1. Project Overview
**Jungle Bushido: Metal Echoes** is a high-octane, side-scrolling pixel-art shooter that blends the frantic run-and-gun gameplay of *Metal Slug* with a unique atmospheric jungle setting and mythical Japanese samurai elements. Players take control of a lone military commando infiltrating a deep jungle occupied by a rogue faction led by ancient samurai spirits.

## 2. Visual Style & Aesthetics
### 2.1 Resolution & Art Style
- **Native Resolution:** 480x270 (16:9 widescreen pixel-perfect ratio).
- **Art Style:** 16-bit "Neo-Geo" inspired pixel art. High contrast, expressive character sprites, and detailed environmental textures.
- **Color Palette:** Dominated by lush jungle greens (emerald, moss, fern) and warm earth tones (sienna, clay). Dramatic use of "Golden Hour" lighting (oranges and deep purples) for sunset stages.

### 2.2 Lighting & Parallax
- **Dynamic Lighting:**
  - **Dappled Sunlight:** Light rays filtering through the canopy using additive blending and animated alpha masks.
  - **Muzzle Flashes:** Instantaneous high-intensity light radii around the weapon barrel.
  - **Explosion Illumination:** Large, expanding warm-colored light circles that briefly illuminate the environment and sprites.
- **Parallax Backgrounds:** 4 distinct layers to create depth:
  1. **Foreground:** Silhouetted foliage and close-up vines (moving fastest).
  2. **Mid-ground:** Playable area with interactable vegetation and platforms.
  3. **Canopy Layer:** Thick trees and swaying branches.
  4. **Distant Mountains:** Misty mountain peaks under a sunrise/sunset sky (moving slowest).

## 3. Character Design & Animation
### 3.1 Protagonist: The Commando
A rugged operative equipped with tactical gear and a headband.
- **Animation States (60 FPS):**
  - **Running:** 8-frame cycle with realistic weight and arm swing.
  - **Jumping:** 6-frame arc (1-2 Takeoff, 3-4 Apex/Airborne, 5-6 Landing).
  - **Shooting Poses:** 4-frame loops for each direction (Forward, Up, Down-Diagonal).
  - **Idle:** Breathing animation (chest expansion), occasional headband flutter, and environmental reaction (wiping sweat or checking gear).
- **Weapon Mechanics:**
  - Unique stances for each weapon type (e.g., bracing for the Rocket Launcher).
  - **Recoil:** 2-frame "kickback" animation for the sprite when firing heavy weapons.

## 4. Gameplay Mechanics
### 4.1 Movement & Controls
- **Variable Jump:** Jump height is determined by button hold duration (short tap for hop, long press for full vertical leap).
- **Precision Platforming:** Tight horizontal air control to navigate narrow jungle platforms.

### 4.2 Weapon System
- **Assault Rifle (Default):** Infinite ammo, medium fire rate, reliable.
- **Heavy Machine Gun (HMG):** High fire rate, slight spread, limited ammo.
- **Rocket Launcher:** Slow fire rate, massive AOE damage, effective against vehicles.
- **Flamethrower:** Short-range continuous damage, ignites enemies and certain environmental blocks.

### 4.3 Destructible Environment
- **Wooden Crates:** Contain power-ups or ammo.
- **Stone Pillars:** Can be toppled to create platforms or crush enemies.
- **Vegetation Barriers:** Thick vines or tall grass that can be cleared with gunfire or fire.
- **Rope Bridges:** Can be destroyed to drop enemies (or the player!) into hazards.

### 4.4 Power-up System
- **Weapon Upgrades:** Increases fire rate or adds "piercing" attributes.
- **Health Restoration:** Rations or Medkits found in crates.
- **Temporary Abilities:** "Bushido Spirit" (short invincibility and melee damage boost).

## 5. Enemy & Boss Design
### 5.1 Jungle Enemies
- **Camouflaged Snipers:** Hidden in trees, signaled by a brief lens glint before firing.
- **Machete Soldiers:** Fast-moving infantry that attempt to close the distance for melee.
- **Armored Vehicles:** Mini-boss style tanks and jeeps with mounted turrets.

### 5.2 Samurai Bosses
#### A. Forest Ronin (Level 2)
- **Phase 1:** Ground-based sword dashes and projectile slashes.
- **Phase 2:** Teleports behind the player; leaves "after-images."
- **Phase 3:** Summons falling bamboo spears; fires massive "Sword Beam" waves.
#### B. Armored Shogun (Level 4)
- **Phase 1:** Slow movement, high defense; uses a massive kanabo (club).
- **Phase 2:** Armor breaks; moves faster with dual katanas and charging thrusts.
- **Phase 3:** Retreats to a mount (mechanized horse); heavy stomping and fire breath.
#### C. Shadow Ninja (Level 6)
- **Phase 1:** Stealth-based; appears briefly to throw barrages of shuriken.
- **Phase 2:** Creates multiple decoys that must be destroyed to find the real boss.
- **Phase 3:** Full screen "Smoke Screen" effects; fast aerial strikes from the ceiling.

## 6. Level Design
### 6.1 Progression (6 Levels)
1. **The Green Gate:** Coastal jungle entrance, tutorial focused.
2. **The Whispering Canopy:** Verticality-focused level ending with the **Forest Ronin**.
3. **Quicksand Valley:** Hazardous marshes and vehicle combat.
4. **The Iron Fortress:** Hidden industrial base in the jungle; ends with **Armored Shogun**.
5. **Waterfall Descent:** High-speed platforming down a massive cliffside.
6. **Ancient Temple Ruins:** The final assault; ends with **Shadow Ninja**.

### 6.2 Hazards & Secrets
- **Hazards:** Quicksand pits (instant death if fully submerged), falling logs, and aggressive wildlife (crocodiles/panthers).
- **Secrets:** Destructible walls marked by subtle cracks leading to "Hidden Buddha Statues" (bonus points/health).

## 7. Audio-Visual Effects
- **Screen Shake:**
  - Low intensity for Assault Rifle.
  - Medium for HMG and Rocket impacts.
  - High for Boss deaths and large explosions.
- **Particles:**
  - Wood splinters from crates.
  - Leaf particles when shooting through trees.
  - Spark/Metal fragments from armored vehicles.
- **UI Design:**
  - Matching pixel art style.
  - Health bar styled as a tactical heart-rate monitor.
  - Ammo count with stylized bullet icons.

## 8. Technical Specifications & Priorities
### 8.1 Technical Specs
- **Engine:** Unity (2D) or Godot.
- **Framerate:** Locked 60fps for gameplay and animations.
- **Input:** Support for Gamepad and Keyboard with rebindable keys.

### 8.2 Implementation Priorities
1. **Tier 1 (Core):** Player movement, variable jump, and basic Assault Rifle.
2. **Tier 2:** Parallax scrolling and basic Jungle Enemy AI.
3. **Tier 3:** Weapon system expansion (HMG, Rocket) and Destructible elements.
4. **Tier 4:** Boss logic and Phase transitions.
5. **Tier 5:** Dynamic lighting, particle effects, and UI polish.
