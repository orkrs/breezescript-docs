# BreezeScript Documentation

> **Version:** 1.0.0-SNAPSHOT  
> **Platform:** Paper 1.21 (Java 21)  
> **Secure server-side JavaScript runtime & custom item registry**

---

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Custom Items](#custom-items)
  - [JSON Format](#json-format)
  - [Material Reference](#material-reference)
  - [Recipes](#recipes)
  - [Item Examples](#item-examples)
- [JavaScript Scripting API](#javascript-scripting-api)
  - [PlayerAPI](#playerapi)
  - [EntityAPI](#entityapi)
  - [WorldAPI](#worldapi)
  - [ItemAPI](#itemapi)
  - [UI_API](#uiapi)
  - [ServerAPI](#serverapi)
  - [StateAPI](#stateapi)
- [Complete Examples](#complete-examples)
  - [ODM Gear](#odm-gear)
  - [Chrono Anchor](#chrono-anchor)
- [Events Reference](#events-reference)
- [Commands](#commands)
- [Permissions](#permissions)
- [Hot Reload](#hot-reload)

---

## Overview

BreezeScript is a Paper 1.21 plugin that provides two powerful features:

1. **Custom Item System** — Define items with display names, lore, custom model data, and crafting recipes using simple JSON files.
2. **JavaScript Runtime** — Write server-side scripts with a secure, sandboxed GraalJS engine. Scripts can react to events, manipulate players, entities, the world, items, UI, and persistent state.

**Key Features:**
- Hot-reload items and scripts without restarting the server (`/bs reload`)
- Secure sandboxing (no native access, no threads, no host class lookup)
- Rich MiniMessage formatting for all text
- Persistent state for players, entities, items, and blocks
- Admin GUI for browsing and giving custom items (`/bs items`)
- Atomic recipe registration with rollback on failure

---

## Quick Start

### Installation

1. Drop the BreezeScript JAR into your server's `plugins/` folder.
2. Restart or reload the server.
3. On first run, BreezeScript creates the following structure:

```
plugins/BreezeScript/
├── items/
│   ├── examples/
│   │   ├── odm_gear.json
│   │   ├── gas_canister.json
│   │   └── chrono_anchor.json
│   └── (your custom items here)
├── scripts/
│   ├── examples/
│   │   ├── odm_gear.js
│   │   └── chrono_anchor.js
│   └── (your custom scripts here)
└── state/
    └── block-state.json
```

### Creating Your First Item

Create `plugins/BreezeScript/items/my_sword.json`:

```json
{
  "id": "my_sword",
  "material": "DIAMOND_SWORD",
  "name": "<gold>My Sword</gold>",
  "lore": [
    "<gray>A powerful starting sword",
    "<green>Right-click to activate"
  ],
  "customModelData": 1001,
  "recipe": {
    "type": "shaped",
    "shape": [" D ", " D ", " S "],
    "key": {
      "D": "DIAMOND",
      "S": "STICK"
    }
  }
}
```

Run `/bs reload` to load it. Use `/bs items` to browse and give items.

### Creating Your First Script

Create `plugins/BreezeScript/scripts/my_script.js`:

```javascript
ServerAPI.onEvent("player_interact", event => {
  const player = ServerAPI.getEventPlayer(event);
  const item = ServerAPI.getEventItem(event);
  
  if (ItemAPI.getCustomId(item) !== "my_sword") return;
  
  ServerAPI.cancelEvent(event);
  
  const loc = PlayerAPI.getLocation(player);
  WorldAPI.strikeLightning(loc, true);
  
  UI_API.sendMessage(player, "<gold>Lightning strike!</gold>");
});
```

Run `/bs reload` to load it.

---

## Custom Items

### JSON Format

Items are defined as JSON files in the `items/` folder. Each file can contain one item definition.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | String | **Yes** | Unique identifier. Format: `namespace:path` or just `path` (uses `breeze:` prefix). Allowed: `[a-z0-9_.-]+(:[a-z0-9_./-]+)?` |
| `material` | String | **Yes** | Valid Bukkit Material name (e.g., `DIAMOND_SWORD`, `STONE`, `PLAYER_HEAD`). Case-insensitive. |
| `name` | String | No | Display name in MiniMessage format. |
| `lore` | String[] | No | Array of lore lines (MiniMessage). Max 100 lines. |
| `customModelData` | Integer | No | Custom model data for resource packs. |
| `recipe` | Object | No | Single recipe definition. |
| `recipes` | Object[] | No | Multiple recipe definitions. |

### Material Reference

Any valid Bukkit Material name works. Common examples:

| Category | Materials |
|----------|-----------|
| Tools | `DIAMOND_SWORD`, `IRON_PICKAXE`, `BOW`, `SHEARS` |
| Armor | `DIAMOND_HELMET`, `CHAINMAIL_CHESTPLATE`, `LEATHER_BOOTS` |
| Resources | `DIAMOND`, `IRON_INGOT`, `GOLD_NUGGET`, `STICK` |
| Blocks | `STONE`, `OAK_PLANKS`, `IRON_BLOCK`, `GRASS_BLOCK` |
| Misc | `PLAYER_HEAD`, `PAPER`, `BOOK`, `GLASS_BOTTLE` |

### Recipes

#### Shaped Recipe

Defines a 1-3 row, 1-3 column crafting grid pattern.

```json
"recipe": {
  "type": "shaped",
  "amount": 1,
  "shape": ["AAA", "ABA", "AAA"],
  "key": {
    "A": "GOLD_INGOT",       // Vanilla material
    "B": "my_namespace:gem"  // Custom item ID
  }
}
```

- `shape`: Array of strings, each 1-3 characters, 1-3 rows
- `key`: Map of character -> material or custom item ID
- `amount`: Result count (1-64, default 1)

#### Shapeless Recipe

Just a list of ingredients (order doesn't matter).

```json
"recipe": {
  "type": "shapeless",
  "amount": 1,
  "ingredients": [
    "GLASS_BOTTLE",
    "GUNPOWDER",
    "BLAZE_POWDER"
  ]
}
```

- `ingredients`: Array of materials and/or custom item IDs
- `amount`: Result count (1-64, default 1)

#### Multiple Recipes

```json
"recipes": [
  {
    "type": "shaped",
    "shape": ["A"],
    "key": { "A": "DIAMOND" }
  },
  {
    "type": "shapeless",
    "ingredients": ["IRON_INGOT", "GOLD_INGOT"]
  }
]
```

### Item Examples

#### Basic Sword

```json
{
  "id": "frost_sword",
  "material": "DIAMOND_SWORD",
  "name": "<gradient:#6bf7ff:#0055ff>Frost Sword</gradient>",
  "lore": [
    "<gray>A blade of eternal ice",
    "",
    "<aqua>✦ Freezes enemies on hit"
  ],
  "customModelData": 1005,
  "recipe": {
    "type": "shaped",
    "shape": [" D ", " D ", " S "],
    "key": {
      "D": "DIAMOND",
      "S": "STICK"
    }
  }
}
```

#### Fuel Canister (Shapeless)

```json
{
  "id": "fuel_canister",
  "material": "GLASS_BOTTLE",
  "name": "<gold>Fuel Canister</gold>",
  "customModelData": 1002,
  "recipe": {
    "type": "shapeless",
    "amount": 1,
    "ingredients": ["GLASS_BOTTLE", "COAL", "BLAZE_POWDER"]
  }
}
```

---

## JavaScript Scripting API

Scripts are JavaScript (ECMAScript 2025) files placed in the `scripts/` folder. They run in a sandboxed GraalJS context with strict security limits.

**Sandbox Limits:**
- No access to host Java classes
- No thread creation
- No native access
- Max 10 million statements per script
- Max 64 scripts
- Max 512 KiB per script

### API Overview

Scripts access 7 global API objects:

```javascript
PlayerAPI   — Player manipulation
EntityAPI   — Entity spawning and control
WorldAPI    — World, blocks, particles, explosions
ItemAPI     — Custom item creation and inventory management
UI_API      — Chat, titles, boss bars, GUIs, holograms
ServerAPI   — Events, timers, commands, broadcasting
StateAPI    — Persistent data storage
```

---

### PlayerAPI

Methods for manipulating players.

#### getName(player)
Returns the player's name.

```javascript
const name = PlayerAPI.getName(player);
UI_API.sendMessage(player, `Hello, ${name}!`);
```

#### getUUID(player)
Returns the player's UUID as a string.

```javascript
const uuid = PlayerAPI.getUUID(player);
```

#### getLocation(player)
Returns the player's location.

```javascript
const loc = PlayerAPI.getLocation(player);
```

#### teleport(player, x, y, z, worldName)
Teleports the player to coordinates. Returns `true` on success.

```javascript
PlayerAPI.teleport(player, 0, 100, 0, "world_nether");
```

#### getHealth(player) / setHealth(player, health)
Get or set health (clamped 0 to max health).

```javascript
const hp = PlayerAPI.getHealth(player);
PlayerAPI.setHealth(player, hp + 4);
```

#### getMaxHealth(player) / setMaxHealth(player, maxHealth)
Get or set max health (clamped 1-2048).

```javascript
PlayerAPI.setMaxHealth(player, 40);
PlayerAPI.setHealth(player, 40);
```

#### getFood(player) / setFood(player, food)
Get or set food level (0-20).

```javascript
PlayerAPI.setFood(player, 20);
```

#### setVelocity(player, x, y, z)
Sets the player's velocity. Each component clamped to ±10.

```javascript
PlayerAPI.setVelocity(player, 0, 1.5, 0);  // Launch upward
```

#### setCooldown(player, material, ticks)
Sets an item cooldown in ticks.

```javascript
PlayerAPI.setCooldown(player, "DIAMOND_SWORD", 20);  // 1 second cooldown
```

#### playSound(player, sound, volume, pitch)
Plays a sound at the player's location.

```javascript
PlayerAPI.playSound(player, "entity_firework_rocket_launch", 1.0, 1.0);
```

#### addPotionEffect(player, effect, ticks, amplifier)
Adds a potion effect.

```javascript
PlayerAPI.addPotionEffect(player, "speed", 200, 2);  // 10 seconds
```

#### hasPermission(player, node)
Checks if the player has a permission.

```javascript
if (PlayerAPI.hasPermission(player, "myplugin.use")) {
  // do something
}
```

#### getX(player), getY(player), getZ(player)
Individual position components.

```javascript
const y = PlayerAPI.getY(player);
if (y < 0) PlayerAPI.teleport(player, 0, 64, 0, "world");
```

#### getWorldName(player)
Returns the world the player is in.

```javascript
const world = PlayerAPI.getWorldName(player);
```

#### isSneaking(player) / isFlying(player)
Boolean state checks.

```javascript
if (PlayerAPI.isSneaking(player)) {
  UI_API.sendMessage(player, "<gray>Stop sneaking!</gray>");
}
```

#### getLevel(player) / setLevel(player, level)
Experience level.

```javascript
const lvl = PlayerAPI.getLevel(player);
PlayerAPI.setLevel(player, lvl + 1);
```

#### setGameMode(player, gameMode)
Sets gamemode. Valid values: `survival`, `creative`, `adventure`, `spectator`.

```javascript
PlayerAPI.setGameMode(player, "adventure");
```

#### getYaw(player) / getPitch(player)
Returns the player's rotation.

```javascript
const yaw = PlayerAPI.getYaw(player);
const pitch = PlayerAPI.getPitch(player);
```

#### getVelocityX(player), getVelocityY(player), getVelocityZ(player)
Velocity components.

```javascript
const vy = PlayerAPI.getVelocityY(player);
```

#### isOnGround(player)
Returns `true` if the player is on the ground.

```javascript
if (!PlayerAPI.isOnGround(player)) {
  PlayerAPI.setVelocity(player, 0, -2, 0);  // Slam down
}
```

#### getRayTraceBlock(player, maxDistance)
Returns the block the player is looking at. Max 256 blocks.

```javascript
const block = PlayerAPI.getRayTraceBlock(player, 50);
if (block !== null) {
  WorldAPI.setBlock(WorldAPI.getBlockLocation(block), "DIAMOND_BLOCK");
}
```

#### getRayTraceEntity(player, maxDistance)
Returns the entity the player is looking at. Max 256 blocks.

```javascript
const target = PlayerAPI.getRayTraceEntity(player, 50);
if (target !== null) {
  EntityAPI.damage(target, 10);
}
```

---

### EntityAPI

Methods for spawning and controlling entities.

#### spawnEntity(location, entityType)
Spawns an entity at a location. Returns the entity.

```javascript
const loc = PlayerAPI.getLocation(player);
const zombie = EntityAPI.spawnEntity(loc, "ZOMBIE");
EntityAPI.setName(zombie, "<red>BOSS Zombie</red>");
EntityAPI.setAI(zombie, false);
```

Common entity types: `ZOMBIE`, `SKELETON`, `CREEPER`, `PIG`, `COW`, `ARMOR_STAND`, `ITEM_FRAME`, `FIREBALL`, `ARROW`, `LIGHTNING_BOLT`.

#### removeEntity(entity)
Removes an entity. Returns `true` on success.

```javascript
EntityAPI.removeEntity(zombie);
```

#### setName(entity, name)
Sets a custom name (MiniMessage format).

```javascript
EntityAPI.setName(entity, "<gradient:#ff0000:#ff8800>Boss</gradient>");
```

#### setAI(entity, boolean)
Enables or disables AI.

```javascript
EntityAPI.setAI(entity, false);  // Freeze entity
```

#### setGravity(entity, boolean)
Enables or disables gravity.

```javascript
EntityAPI.setGravity(entity, false);  // Floating entity
```

#### damage(entity, amount)
Damages a living entity. Max 2048 damage.

```javascript
EntityAPI.damage(entity, 20);
```

#### heal(entity, amount)
Heals a living entity.

```javascript
EntityAPI.heal(entity, 10);
```

#### setEquipment(entity, slotName, itemStack)
Sets equipment in a slot.

```javascript
const helmet = ItemAPI.createCustomItem("breeze:custom_helmet", 1);
EntityAPI.setEquipment(zombie, "HEAD", helmet);
```

Slots: `HAND`, `OFF_HAND`, `HEAD`, `CHEST`, `LEGS`, `FEET`.

#### getUUID(entity)
Returns entity UUID as string.

```javascript
const uuid = EntityAPI.getUUID(entity);
```

#### getType(entity)
Returns the entity type string key.

```javascript
const type = EntityAPI.getType(entity);
```

#### getLocation(entity)
Returns entity location.

```javascript
const loc = EntityAPI.getLocation(entity);
```

#### setVelocity(entity, x, y, z)
Sets velocity. Each component clamped to ±10.

```javascript
EntityAPI.setVelocity(entity, 0, 1, 0);
```

#### teleport(entity, location)
Teleports entity.

```javascript
const targetLoc = PlayerAPI.getLocation(player);
EntityAPI.teleport(entity, targetLoc);
```

---

### WorldAPI

Methods for world and block manipulation.

#### getBlock(location)
Returns the block at a location.

```javascript
const block = WorldAPI.getBlock(loc);
```

#### setBlock(location, material)
Sets a block. Automatically clears any persistent block state. Returns `true` on success.

```javascript
WorldAPI.setBlock(loc, "DIAMOND_BLOCK");
```

#### spawnParticle(location, particle, count, dx, dy, dz, speed)
Spawns particles at a location.

```javascript
const loc = PlayerAPI.getLocation(player);
WorldAPI.spawnParticle(loc, "FLAME", 50, 0.5, 0.5, 0.5, 0.1);
```

Common particles: `FLAME`, `HEART`, `CRIT`, `ENCHANTMENT_TABLE`, `CLOUD`, `PORTAL`, `EXPLOSION`, `REDSTONE`.

#### strikeLightning(location, dealDamage)
Strikes lightning. Returns the lightning bolt entity. Set `dealDamage` to `false` for visual-only lightning.

```javascript
WorldAPI.strikeLightning(loc, true);   // Damaging lightning
WorldAPI.strikeLightning(loc, false);  // Visual only
```

#### createExplosion(location, power, setFire, breakBlocks)
Creates an explosion. Power max 15.

```javascript
WorldAPI.createExplosion(loc, 4, false, true);  // Explosion, no fire, breaks blocks
WorldAPI.createExplosion(loc, 2, true, false);   // Small fire, no block damage
```

#### getNearbyEntities(location, radius)
Returns entities within radius. Max 256 radius.

```javascript
const entities = WorldAPI.getNearbyEntities(loc, 10);
entities.forEach(e => {
  EntityAPI.damage(e, 5);
});
```

#### getTime(location) / setTime(location, time)
World time (0-24000 ticks).

```javascript
const time = WorldAPI.getTime(loc);
WorldAPI.setTime(loc, 1000);  // Dawn
```

#### getHighestBlockY(location)
Returns the highest non-air block Y at the location's coordinates.

```javascript
const y = WorldAPI.getHighestBlockY(loc);
```

#### isChunkLoaded(location)
Checks if the chunk at the location is loaded.

```javascript
if (WorldAPI.isChunkLoaded(loc)) {
  // Safe to modify blocks
}
```

#### createLocation(worldName, x, y, z)
Creates a location object.

```javascript
const spawn = WorldAPI.createLocation("world", 0, 64, 0);
```

#### offset(location, x, y, z)
Offsets a location. Each component max ±1024.

```javascript
const above = WorldAPI.offset(loc, 0, 3, 0);
```

#### getBlockType(location)
Returns the material key of the block at the location.

```javascript
const type = WorldAPI.getBlockType(loc);
// e.g., "minecraft:stone", "minecraft:diamond_block"
```

#### getBlockLocation(block)
Returns the location of a block object.

```javascript
const blockLoc = WorldAPI.getBlockLocation(block);
```

#### getLocationX(location), getLocationY(location), getLocationZ(location)
Location coordinate components.

```javascript
const x = WorldAPI.getLocationX(loc);
const z = WorldAPI.getLocationZ(loc);
```

#### getLocationWorld(location)
Returns the world name of a location.

```javascript
const worldName = WorldAPI.getLocationWorld(loc);
```

---

### ItemAPI

Methods for item creation and inventory management.

#### createCustomItem(customId, amount)
Creates a custom item stack. Amount clamped 1-99.

```javascript
const item = ItemAPI.createCustomItem("breeze:odm_gear", 1);
```

#### giveItem(player, customId, amount)
Gives items to a player. Drops overflow on the ground. Returns `false` if the custom ID doesn't exist.

```javascript
ItemAPI.giveItem(player, "breeze:fuel_canister", 3);
```

#### hasItem(player, customId, amount)
Checks if the player has enough of a custom item. Returns `boolean`.

```javascript
if (ItemAPI.hasItem(player, "breeze:fuel_canister", 1)) {
  // Has at least 1
}
```

#### takeItem(player, customId, amount)
Removes items from a player's inventory. Returns `false` if the player doesn't have enough.

```javascript
const taken = ItemAPI.takeItem(player, "breeze:fuel_canister", 1);
if (taken) {
  // Successfully removed
}
```

#### getItemInHand(player)
Returns the ItemStack in the player's main hand.

```javascript
const held = ItemAPI.getItemInHand(player);
if (ItemAPI.isCustomItem(held)) {
  const id = ItemAPI.getCustomId(held);
}
```

#### getCustomId(itemStack)
Returns the custom item ID, or `null` if not a custom item.

```javascript
const id = ItemAPI.getCustomId(item);
if (id === "breeze:odm_gear") {
  // ODM gear logic
}
```

#### modifyLore(itemStack, loreValue)
Sets the lore of an item. Accepts a string or an array of strings. Max 100 lines if array.

```javascript
// Single line
ItemAPI.modifyLore(item, "<gray>Uses: 5/5");

// Multiple lines
ItemAPI.modifyLore(item, [
  "<gray>A legendary sword",
  "",
  "<gold>✦ Right-click to activate"
]);
```

#### modifyName(itemStack, name)
Sets the display name (MiniMessage format).

```javascript
ItemAPI.modifyName(item, "<gradient:#ff0000:#ff8800>Legendary Sword</gradient>");
```

#### getAmount(itemStack)
Returns the stack size.

```javascript
const count = ItemAPI.getAmount(item);
```

#### getMaterial(itemStack)
Returns the material key.

```javascript
const mat = ItemAPI.getMaterial(item);
// e.g., "minecraft:diamond_sword"
```

#### isCustomItem(itemStack)
Returns `true` if the item is a registered custom item.

```javascript
if (ItemAPI.isCustomItem(item)) {
  // Handle custom item
}
```

---

### UI_API

Methods for UI and messaging.

#### sendMessage(player, message)
Sends a chat message (MiniMessage).

```javascript
UI_API.sendMessage(player, "<gold>Welcome to the server!</gold>");
UI_API.sendMessage(player, "<red><bold>WARNING:</bold></red> <gray>Dangerous area ahead");
```

#### sendActionBar(player, message)
Sends an action bar message.

```javascript
UI_API.sendActionBar(player, "<gold>⚡ Ready to use!</gold>");
```

#### sendTitle(player, title, subtitle, fadeIn, stay, fadeOut)
Sends a title. All times in ticks (max 72000 = 1 hour).

```javascript
UI_API.sendTitle(player, 
  "<red>Boss Fight!</red>", 
  "<gray>A massive zombie appears", 
  10,  // fade in
  40,  // stay
  10   // fade out
);
```

#### showBossBar(player, id, title, color, style, progress)
Shows a boss bar. Boss bars are global per ID — all players with the same ID see the same bar. Progress is 0.0 to 1.0.

Colors: `BLUE`, `GREEN`, `PINK`, `PURPLE`, `RED`, `WHITE`, `YELLOW`  
Styles: `PROGRESS`, `NOTCHED_6`, `NOTCHED_10`, `NOTCHED_12`, `NOTCHED_20`, `SEGMENTED_6`, `SEGMENTED_10`, `SEGMENTED_12`, `SEGMENTED_20`

```javascript
UI_API.showBossBar(player, "gas_level", "<gold>Gas Level", "YELLOW", "PROGRESS", 1.0);
```

#### updateBossBar(id, progress)
Updates a global boss bar's progress.

```javascript
UI_API.updateBossBar("gas_level", 0.5);
```

#### removeBossBar(player, id)
Removes a boss bar from a player.

```javascript
UI_API.removeBossBar(player, "gas_level");
```

#### openCustomGUI(player, title, rows, itemsMap)
Opens a protected chest GUI (players can't take items from it). 1-6 rows. Items is a map of slot number (0-based) to ItemStack.

```javascript
const sword = ItemAPI.createCustomItem("breeze:my_sword", 1);
const potion = ItemAPI.createCustomItem("breeze:health_potion", 1);

const items = {};
items[0] = sword;
items[4] = potion;
items[8] = sword;

UI_API.openCustomGUI(player, "My Menu", 1, items);
```

#### spawnHologram(location, text)
Spawns a floating text display (hologram). Returns the entity ID (integer). Text supports MiniMessage.

```javascript
const loc = WorldAPI.offset(PlayerAPI.getLocation(player), 0, 2, 0);
const holoId = UI_API.spawnHologram(loc, "<gold>Treasure!</gold>");
```

#### closeGUI(player)
Closes a player's open inventory.

```javascript
UI_API.closeGUI(player);
```

---

### ServerAPI

Methods for events, timers, broadcasting, and server info.

#### onEvent(eventName, callback)
Registers an event listener. The callback receives the event object.

**Built-in event name aliases:**

| Alias | Full Bukkit Class |
|-------|-------------------|
| `player_join` | `org.bukkit.event.player.PlayerJoinEvent` |
| `player_quit` | `org.bukkit.event.player.PlayerQuitEvent` |
| `player_interact` | `org.bukkit.event.player.PlayerInteractEvent` |

You can also use any full Bukkit event class path:

```javascript
// Using aliases
ServerAPI.onEvent("player_interact", event => {
  const player = ServerAPI.getEventPlayer(event);
  const action = ServerAPI.getEventAction(event);
  const item = ServerAPI.getEventItem(event);
});

// Using full class paths
ServerAPI.onEvent("org.bukkit.event.entity.EntityDamageEvent", event => {
  // Handle damage
});

ServerAPI.onEvent("org.bukkit.event.player.PlayerJoinEvent", event => {
  const player = ServerAPI.getEventPlayer(event);
  UI_API.sendMessage(player, "<gold>Welcome!</gold>");
});
```

#### cancelEvent(event)
Cancels a cancellable event.

```javascript
ServerAPI.onEvent("player_interact", event => {
  const item = ServerAPI.getEventItem(event);
  if (ItemAPI.getCustomId(item) === "breeze:my_sword") {
    ServerAPI.cancelEvent(event);
  }
});
```

#### setTimeout(callback, ticks)
Runs a function once after the specified ticks. Returns a task ID, or -1 on failure.

```javascript
ServerAPI.setTimeout(() => {
  UI_API.sendMessage(player, "<red>Time's up!</red>");
}, 20);  // 1 second
```

#### setInterval(callback, ticks)
Runs a function repeatedly every specified ticks. Returns a task ID, or -1 on failure.

```javascript
const taskId = ServerAPI.setInterval(() => {
  UI_API.sendActionBar(player, `<gold>❤ ${PlayerAPI.getHealth(player).toFixed(1)}</gold>`);
}, 5);  // Every 5 ticks
```

#### cancelTask(taskId)
Cancels a scheduled task.

```javascript
ServerAPI.cancelTask(taskId);
```

#### broadcast(message)
Broadcasts a MiniMessage to all online players.

```javascript
ServerAPI.broadcast("<gold><bold>» <reset><gray>A player found a legendary item!");
```

#### executeCommand(sender, command)
Executes a command as a sender (can be player name or `"console"`).

```javascript
ServerAPI.executeCommand("console", "say Hello from BreezeScript!");
ServerAPI.executeCommand(player, "fly");
```

#### log(level, message)
Logs a message to the plugin logger.

Levels: `info`, `warn`, `error`, `debug`

```javascript
ServerAPI.log("info", "Player activated the sword!");
ServerAPI.log("error", "Something went wrong");
```

#### getEventPlayer(event)
Gets the player from a `PlayerEvent`.

```javascript
ServerAPI.onEvent("player_join", event => {
  const player = ServerAPI.getEventPlayer(event);
});
```

#### getEventAction(event)
Gets the action string from a `PlayerInteractEvent`. Returns `"RIGHT_CLICK_AIR"`, `"RIGHT_CLICK_BLOCK"`, `"LEFT_CLICK_AIR"`, `"LEFT_CLICK_BLOCK"`, or `"PHYSICAL"`.

```javascript
ServerAPI.onEvent("player_interact", event => {
  const action = ServerAPI.getEventAction(event);
  if (action.includes("RIGHT_CLICK")) {
    // Handle right click
  }
});
```

#### getEventItem(event)
Gets the item from a `PlayerInteractEvent`.

```javascript
ServerAPI.onEvent("player_interact", event => {
  const item = ServerAPI.getEventItem(event);
  if (ItemAPI.isCustomItem(item)) {
    const id = ItemAPI.getCustomId(item);
  }
});
```

#### getOnlinePlayers()
Returns a list of all online players.

```javascript
const players = ServerAPI.getOnlinePlayers();
players.forEach(p => {
  UI_API.sendMessage(p, "<gray>Server maintenance in 5 minutes");
});
```

#### getPlayer(name)
Gets a player by exact name.

```javascript
const target = ServerAPI.getPlayer("Notch");
if (target !== null) {
  UI_API.sendMessage(target, "<gold>You've been summoned!");
}
```

#### isPrimaryThread()
Returns `true` if the script is running on the server's main thread.

```javascript
if (ServerAPI.isPrimaryThread()) {
  // Safe to modify world
}
```

#### getCurrentTick()
Returns the current server tick.

```javascript
const tick = ServerAPI.getCurrentTick();
```

#### getTPS()
Returns the server TPS array (1m, 5m, 15m averages).

```javascript
const tps = ServerAPI.getTPS();
UI_API.sendActionBar(player, `TPS: ${tps[0].toFixed(1)}`);
```

#### getOnlinePlayerCount()
Returns the number of online players.

```javascript
const count = ServerAPI.getOnlinePlayerCount();
```

#### getOnlinePlayer(index)
Gets a player by index (0 to `getOnlinePlayerCount() - 1`).

```javascript
for (let i = 0; i < ServerAPI.getOnlinePlayerCount(); i++) {
  const p = ServerAPI.getOnlinePlayer(i);
}
```

#### getUnixTimeMillis()
Returns the current system time in milliseconds.

```javascript
const start = ServerAPI.getUnixTimeMillis();
// ... do something ...
const elapsed = ServerAPI.getUnixTimeMillis() - start;
```

---

### StateAPI

Methods for persistent data storage. Data persists across server restarts.

**Storage methods:**
- Players: Persistent Data Container (stored with the player)
- Entities: Persistent Data Container (stored with the entity)
- Items: Persistent Data Container (stored on the item)
- Blocks: JSON file (stored in `plugins/BreezeScript/state/block-state.json`)

All state methods return strings. Values are JSON-encoded strings, so you can store any simple value.

#### getPlayerState(player, key, fallback)
Gets a player's persisted state. Returns `fallback` if not found.

```javascript
const kills = StateAPI.getPlayerState(player, "kills", "0");
const parsed = parseInt(kills);
StateAPI.setPlayerState(player, "kills", String(parsed + 1));
```

#### setPlayerState(player, key, value)
Sets a player's state. Returns `true` on success.

```javascript
StateAPI.setPlayerState(player, "last_location", JSON.stringify({
  x: PlayerAPI.getX(player),
  y: PlayerAPI.getY(player),
  z: PlayerAPI.getZ(player)
}));
```

#### removePlayerState(player, key)
Removes a player's state key.

```javascript
StateAPI.removePlayerState(player, "temp_data");
```

#### getEntityState(entity, key, fallback)
Gets entity state.

```javascript
const state = StateAPI.getEntityState(entity, "owner", "none");
```

#### setEntityState(entity, key, value)
Sets entity state.

```javascript
StateAPI.setEntityState(entity, "owner", PlayerAPI.getUUID(player));
```

#### removeEntityState(entity, key)
Removes entity state.

```javascript
StateAPI.removeEntityState(entity, "owner");
```

#### getItemState(itemStack, key, fallback)
Gets item state.

```javascript
const uses = StateAPI.getItemState(item, "uses_remaining", "3");
```

#### setItemState(itemStack, key, value)
Sets item state.

```javascript
StateAPI.setItemState(item, "owner", PlayerAPI.getUUID(player));
```

#### removeItemState(itemStack, key)
Removes item state.

```javascript
StateAPI.removeItemState(item, "owner");
```

#### getBlockState(block, key, fallback)
Gets block state. Data is persisted in a JSON file and automatically cleaned up when blocks are broken, burned, or exploded.

```javascript
const block = PlayerAPI.getRayTraceBlock(player, 10);
if (block !== null) {
  const owner = StateAPI.getBlockState(block, "owner", "none");
  if (owner === PlayerAPI.getUUID(player)) {
    // Player owns this block
  }
}
```

#### setBlockState(block, key, value)
Sets block state. Returns `true` on success.

```javascript
StateAPI.setBlockState(block, "placed_by", PlayerAPI.getUUID(player));
```

#### removeBlockState(block, key)
Removes block state.

```javascript
StateAPI.removeBlockState(block, "placed_by");
```

---

## Complete Examples

### ODM Gear

A full Attack on Titan inspired movement system with grappling hooks and gas boost.

**Item Definition** (`items/examples/odm_gear.json`):

```json
{
  "id": "breeze:odm_gear",
  "material": "SHEARS",
  "name": "<gradient:#b7d5e5:#f5fbff><bold>ODM Gear</bold></gradient>",
  "lore": [
    "",
    "<gradient:#dff7ff:#8ed8ed><bold>Gas Canister</bold></gradient>",
    "<gray>Gas Level: <white>100%"
  ],
  "customModelData": 1001,
  "recipe": {
    "type": "shaped",
    "amount": 1,
    "shape": ["IGI", "ISI", "L L"],
    "key": {
      "I": "IRON_INGOT",
      "G": "breeze:gas_canister",
      "S": "SHEARS",
      "L": "LEATHER"
    }
  }
}
```

**Mechanics Script** (`scripts/examples/odm_gear.js`):

```javascript
const GRAPPLE_SPEED = 1.8;
const GAS_BOOST = 2.5;
const GAS_DRAIN_PER_TICK = 0.5;
const MAX_GAS = 100;

function getGasLevel(item) {
    const stored = StateAPI.getItemState(item, "odm_gas", String(MAX_GAS));
    return Math.min(MAX_GAS, Math.max(0, parseFloat(stored)));
}

function setGasLevel(item, level) {
    const clamped = Math.min(MAX_GAS, Math.max(0, level));
    StateAPI.setItemState(item, "odm_gas", String(clamped));
    updateGasLore(item, clamped);
}

function updateGasLore(item, level) {
    const pct = (level / MAX_GAS) * 100;
    const color = pct > 50 ? "<green>" : (pct > 25 ? "<gold>" : "<red>");
    ItemAPI.modifyLore(item, [
        "",
        "<gradient:#dff7ff:#8ed8ed><bold>Gas Canister</bold></gradient>",
        "<gray>Gas Level: " + color + Math.floor(pct) + "%"
    ]);
}

ServerAPI.onEvent("player_interact", event => {
    const player = ServerAPI.getEventPlayer(event);
    const item = ServerAPI.getEventItem(event);
    if (ItemAPI.getCustomId(item) !== "breeze:odm_gear") return;
    const action = ServerAPI.getEventAction(event);
    if (!action.includes("RIGHT_CLICK")) return;

    ServerAPI.cancelEvent(event);

    if (PlayerAPI.getLevel(player) < 1) {
        UI_API.sendMessage(player, "<red>Need 1 XP level to boost!</red>");
        return;
    }

    const gas = getGasLevel(item);
    if (gas <= 0) {
        UI_API.sendMessage(player, "<red>Gas canister is empty!</red>");
        return;
    }

    const yaw = PlayerAPI.getYaw(player);
    const pitch = PlayerAPI.getPitch(player);
    const radYaw = yaw * Math.PI / 180;
    const radPitch = pitch * Math.PI / 180;
    const dx = -Math.sin(radYaw) * Math.cos(radPitch) * GAS_BOOST;
    const dy = -Math.sin(radPitch) * GAS_BOOST;
    const dz = Math.cos(radYaw) * Math.cos(radPitch) * GAS_BOOST;

    PlayerAPI.setVelocity(player, dx, dy, dz);
    PlayerAPI.setLevel(player, PlayerAPI.getLevel(player) - 1);

    const loc = PlayerAPI.getLocation(player);
    WorldAPI.spawnParticle(loc, "CLOUD", 20, 0.3, 0.3, 0.3, 0.3);
    PlayerAPI.playSound(player, "entity_firework_rocket_blast", 0.6, 1.2);

    setGasLevel(item, gas - 5);

    // Continuous gas drain while airborne
    const drainTask = ServerAPI.setInterval(() => {
        if (PlayerAPI.isOnGround(player) || PlayerAPI.isFlying(player)) {
            ServerAPI.cancelTask(drainTask);
            return;
        }

        const held = ItemAPI.getItemInHand(player);
        if (ItemAPI.getCustomId(held) !== "breeze:odm_gear") {
            ServerAPI.cancelTask(drainTask);
            return;
        }

        let remaining = getGasLevel(held);
        if (remaining <= 0) {
            UI_API.sendMessage(player, "<red>Gas depleted!</red>");
            ServerAPI.cancelTask(drainTask);
            return;
        }

        remaining = Math.max(0, remaining - GAS_DRAIN_PER_TICK);
        setGasLevel(held, remaining);
    }, 5);
});

// Grapple hook on left click
ServerAPI.onEvent("player_interact", event => {
    const player = ServerAPI.getEventPlayer(event);
    const item = ServerAPI.getEventItem(event);
    if (ItemAPI.getCustomId(item) !== "breeze:odm_gear") return;
    const action = ServerAPI.getEventAction(event);
    if (!action.includes("LEFT_CLICK")) return;

    ServerAPI.cancelEvent(event);

    const gas = getGasLevel(item);
    if (gas <= 0) {
        UI_API.sendMessage(player, "<red>Gas canister is empty!</red>");
        return;
    }

    const target = PlayerAPI.getRayTraceBlock(player, 80);
    if (target === null) {
        UI_API.sendMessage(player, "<red>No block in range!</red>");
        return;
    }

    const targetLoc = WorldAPI.getBlockLocation(target);
    const playerLoc = PlayerAPI.getLocation(player);
    const dx = WorldAPI.getLocationX(targetLoc) - WorldAPI.getLocationX(playerLoc);
    const dy = WorldAPI.getLocationY(targetLoc) - WorldAPI.getLocationY(playerLoc);
    const dz = WorldAPI.getLocationZ(targetLoc) - WorldAPI.getLocationZ(playerLoc);
    const dist = Math.sqrt(dx * dx + dy * dy + dz * dz);
    if (dist < 0.01) return;

    PlayerAPI.setVelocity(player,
        (dx / dist) * GRAPPLE_SPEED,
        (dy / dist) * GRAPPLE_SPEED,
        (dz / dist) * GRAPPLE_SPEED
    );

    PlayerAPI.playSound(player, "entity_arrow_shoot", 0.5, 0.5);

    // Visual grapple line
    const grappleTask = ServerAPI.setInterval(() => {
        const pLoc = PlayerAPI.getLocation(player);
        WorldAPI.spawnParticle(pLoc, "CRIT", 3, 0.2, 0.2, 0.2, 0);
    }, 2);

    ServerAPI.setTimeout(() => {
        ServerAPI.cancelTask(grappleTask);
    }, 30);
});
```

### Chrono Anchor

A personal time-rewind mechanic. Place an anchor to save your state, then activate it to return.

**Item Definition** (`items/examples/chrono_anchor.json`):

```json
{
  "id": "breeze:chrono_anchor",
  "material": "ENDER_EYE",
  "name": "<gradient:#d4a2ff:#b57eff><bold>Chrono Anchor</bold></gradient>",
  "lore": [
    "<gray>Right-click a block to set anchor",
    "<gray>Right-click air to rewind"
  ],
  "customModelData": 1003,
  "recipe": {
    "type": "shaped",
    "shape": [" E ", "ECE", " E "],
    "key": {
      "E": "ENDER_EYE",
      "C": "CLOCK"
    }
  }
}
```

**Mechanics Script** (`scripts/examples/chrono_anchor.js`):

```javascript
const ANCHOR_PREFIX = "chrono_";

ServerAPI.onEvent("player_interact", event => {
    const player = ServerAPI.getEventPlayer(event);
    const item = ServerAPI.getEventItem(event);
    if (ItemAPI.getCustomId(item) !== "breeze:chrono_anchor") return;
    const action = ServerAPI.getEventAction(event);
    if (!action.includes("RIGHT_CLICK")) return;

    ServerAPI.cancelEvent(event);

    if (action === "RIGHT_CLICK_BLOCK") {
        // Place anchor
        const block = PlayerAPI.getRayTraceBlock(player, 10);
        if (block === null) return;

        const loc = WorldAPI.getBlockLocation(block);
        const x = WorldAPI.getLocationX(loc);
        const y = WorldAPI.getLocationY(loc) + 1;
        const z = WorldAPI.getLocationZ(loc);
        const world = WorldAPI.getLocationWorld(loc);

        StateAPI.setPlayerState(player, ANCHOR_PREFIX + "world", world);
        StateAPI.setPlayerState(player, ANCHOR_PREFIX + "x", String(x));
        StateAPI.setPlayerState(player, ANCHOR_PREFIX + "y", String(y));
        StateAPI.setPlayerState(player, ANCHOR_PREFIX + "z", String(z));
        StateAPI.setPlayerState(player, ANCHOR_PREFIX + "health", String(PlayerAPI.getHealth(player)));
        StateAPI.setPlayerState(player, ANCHOR_PREFIX + "food", String(PlayerAPI.getFood(player)));

        WorldAPI.spawnParticle(loc, "PORTAL", 30, 0.5, 0.5, 0.5, 1);
        PlayerAPI.playSound(player, "block_end_portal_frame_fill", 0.8, 1.0);
        UI_API.sendMessage(player, "<light_purple>Chrono Anchor placed!</light_purple>");

    } else if (action === "RIGHT_CLICK_AIR") {
        // Rewind
        const wx = StateAPI.getPlayerState(player, ANCHOR_PREFIX + "x", null);
        if (wx === null) {
            UI_API.sendMessage(player, "<red>No anchor set!</red>");
            return;
        }

        const world = StateAPI.getPlayerState(player, ANCHOR_PREFIX + "world", "world");
        const x = parseFloat(wx);
        const y = parseFloat(StateAPI.getPlayerState(player, ANCHOR_PREFIX + "y", "0"));
        const z = parseFloat(StateAPI.getPlayerState(player, ANCHOR_PREFIX + "z", "0"));
        const health = parseFloat(StateAPI.getPlayerState(player, ANCHOR_PREFIX + "health", "20"));
        const food = parseInt(StateAPI.getPlayerState(player, ANCHOR_PREFIX + "food", "20"));

        const targetLoc = WorldAPI.createLocation(world, x, y, z);
        PlayerAPI.teleport(player, x, y, z, world);
        PlayerAPI.setHealth(player, health);
        PlayerAPI.setFood(player, food);

        WorldAPI.spawnParticle(targetLoc, "REVOTE", 50, 0.5, 1, 0.5, 0.5);
        PlayerAPI.playSound(player, "item_chorus_fruit_teleport", 1.0, 1.0);
        UI_API.sendTitle(player, "", "<yellow>★ Rewind ★</yellow>", 5, 15, 5);

        // Clean up anchor
        StateAPI.removePlayerState(player, ANCHOR_PREFIX + "world");
        StateAPI.removePlayerState(player, ANCHOR_PREFIX + "x");
        StateAPI.removePlayerState(player, ANCHOR_PREFIX + "y");
        StateAPI.removePlayerState(player, ANCHOR_PREFIX + "z");
        StateAPI.removePlayerState(player, ANCHOR_PREFIX + "health");
        StateAPI.removePlayerState(player, ANCHOR_PREFIX + "food");
    }
});
```

---

## Events Reference

### Built-in Event Aliases

| Alias | Event Class | Usage |
|-------|-------------|-------|
| `player_join` | `PlayerJoinEvent` | Player connects to the server |
| `player_quit` | `PlayerQuitEvent` | Player disconnects |
| `player_interact` | `PlayerInteractEvent` | Player right/left clicks |

### Full Event Class Paths

You can listen to any Bukkit event by using its full class path:

```javascript
ServerAPI.onEvent("org.bukkit.event.entity.EntityDamageEvent", event => {
    // event is the Java EntityDamageEvent object
});

ServerAPI.onEvent("org.bukkit.event.player.PlayerMoveEvent", event => {
    const player = ServerAPI.getEventPlayer(event);
    ServerAPI.cancelEvent(event);  // Freeze player
});

ServerAPI.onEvent("org.bukkit.event.block.BlockBreakEvent", event => {
    ServerAPI.cancelEvent(event);
});
```

### Common Bukkit Events

| Full Path | Description |
|-----------|-------------|
| `org.bukkit.event.player.PlayerInteractEvent` | Player interacts with a block or air |
| `org.bukkit.event.player.PlayerJoinEvent` | Player joins the server |
| `org.bukkit.event.player.PlayerQuitEvent` | Player leaves the server |
| `org.bukkit.event.player.PlayerMoveEvent` | Player moves |
| `org.bukkit.event.player.PlayerToggleSneakEvent` | Player starts/stops sneaking |
| `org.bukkit.event.entity.EntityDamageEvent` | Entity takes damage |
| `org.bukkit.event.entity.EntityDeathEvent` | Entity dies |
| `org.bukkit.event.block.BlockBreakEvent` | Block is broken |
| `org.bukkit.event.block.BlockPlaceEvent` | Block is placed |
| `org.bukkit.event.inventory.InventoryClickEvent` | Inventory is clicked |
| `org.bukkit.event.entity.ProjectileHitEvent` | Projectile hits something |
| `org.bukkit.event.entity.FoodLevelChangeEvent` | Player food changes |

---

## Commands

| Command | Alias | Description | Permission |
|---------|-------|-------------|------------|
| `/breezescript reload` | `/bs reload` | Hot-reload all items and scripts | `breezescript.reload` |
| `/breezescript items [page]` | `/bs items` | Open admin item GUI | `breezescript.items` |

### /breezescript reload (alias: /bs reload)

Validates and reloads all items and scripts atomically. If validation fails (e.g., missing recipe ingredients, script syntax error), the old runtime stays active and errors are reported.

```
/bs reload
```

### /breezescript items [page] (alias: /bs items)

Opens a paginated GUI showing all registered custom items. Click an item to get 1, shift-click to get a full stack.

```
/bs items       # Open page 1
/bs items 3     # Open page 3
```

---

## Permissions

| Permission | Default | Description |
|------------|---------|-------------|
| `breezescript.reload` | `op` | Reload BreezeScript items and scripts |
| `breezescript.items` | `op` | Open the admin item menu |

---

## Hot Reload

BreezeScript uses a **prepare-then-swap** pattern for safe hot reloading:

1. **Validation Phase**: All item JSON files are parsed, materials validated, recipe ingredients checked. All script files are syntax-checked by GraalJS. If ANY file fails validation, the reload is aborted with detailed error messages.
2. **Recipe Registration**: Old recipes are removed, new recipes are registered atomically. If any recipe fails, the operation rolls back.
3. **Runtime Swap**: Old script contexts are discarded, new contexts are created and made active. Old timers and event listeners are automatically cleaned up.

**To reload:**

```
/bs reload
```

You can also use the example files as templates — they auto-install on first run (existing files are backed up).

---

*BreezeScript v1.0.0-SNAPSHOT — Paper 1.21 — Java 21*
