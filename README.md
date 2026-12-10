# Low Deep

**Low Deep** is a 2D pixel-art action-platformer in its early stages, the explore-and-unlock kind (a "Metroidvania"). You play a small traveller with a lantern, going deeper and deeper underground through **nine worlds** stacked one below the other.

**What you do**
- **Explore** rooms full of ladders, ledges, spikes, lava and hidden walls you can break open.
- **Fight** with a sword and a shield. You can strike up and down, and raising the shield just before a hit is a parry. Enemies drop **souls**, which you spend like money.
- **Find relics** that give you new moves:
  - Moth Wings: double jump
  - Ember Dash: a quick dash
  - Root Grip: slide down walls and jump off them
  - Raven Plume: a third jump, in the last world only
- **Collect heartshards** to open the sealed door in each world.
- **Rest at lanterns** to save, heal fully and bring the enemies back.
- **Shop** with merchants for potions, stronger swords, extra hearts and the Barrier Shield.
- **If you die**, a ghost keeps your souls. Strike it 3 times to get them back.

**The twist:** each time you fall into a new world, you lose your relics and have to find them again, and they're hidden better each time.

**The worlds and bosses**

| World | Name | Boss |
|---|---|---|
| 1 | Upper Roots | Ashling |
| 2 | The Hollow Below | The Bone Warden and the Hive Queen |
| 3 | The Cinder Deep | The Cinder Dragon |
| 4 | The Sunken Abyss | The Big Troll |
| 5 | Dragula's Keep | Dragula |
| 6 | The Silk Depths | The Queen Spider Web |
| 7 | The Golden Hive | The Twin Queens |
| 8 | The Stone Cathedral | The Gargoyle |
| 9 | The Black Deep | The Big Giant (final boss) |

Every boss has two phases: at half health it gets angrier and gains new attacks. You can rematch a beaten boss at its lantern, but you get no souls for winning again.

**The goal:** reach the bottom of the Black Deep, defeat the Big Giant, and see "You conquered all nine worlds."

The game also has changeable keyboard and gamepad controls, music for each world and boss, a map that marks merchants and bosses, and Audio Assist (F2) for blind players.

---

| | Keyboard | Controller | Touch |
|---|---|---|---|
| Shoot (1 Mana) | F or K | RT | SHOOT |
| Lock on / next target / off | R | R3 | LOCK |
| Drink a potion | Q | RB | potion button |
| Switch the potion between hearts and Mana | hold ↓ + Q | hold down + RB | tap the ⇄ chip |

**Mana**
- You start with 5. It shows as blue diamonds to the right of your hearts.
- It doesn't come back on its own. Potions, resting at a lantern, respawning and beating a boss refill it.
- Every boss that gives +1 max heart now also gives +1 max Mana, so beating all of them brings you to 12. The Gargoyle and the Big Giant don't add any.

**Shooting**
- A shot does the same damage as one sword swing, to enemies and bosses alike.
- It flies for 3 seconds (about 70% of a room) and stops when it hits a wall.
- With 0 Mana nothing fires: you get a "No Mana" message and use your sword instead.

**Lock-on**
- The first press picks the nearest enemy or boss and puts a blue reticle around it. Each press after that moves to the next target, and after the last one it turns off.
- Locked shots curve toward the target, even one above you.

**Potions**
- It's still one potion in the same bag of 10, on the same button.
- The switch picks what the next drink restores: 3 hearts or 3 Mana. The button shows ♥ or ✦ so you can see which.
- Flipping the switch doesn't use a potion, and the game remembers your setting.

**Shops**
- **World 7:** new +5 Mana Potion for 4500 souls (key 3 / RB). After it, a Mana drink restores 5.
- **World 8:** the 3 Heart Refill is gone. In its place is Far Shot for 5000 souls (key 1 / X), which makes shots fly 6 seconds, across the whole room.

**Choices I made myself:**
- **Keys and controller buttons:** F/K and R on the keyboard, and RT on the controller. All of them can be changed in Controls.
- **+5 Mana Potion price:** 4500 souls, matching the +5 Health Potion.
- **Secret walls:** shots can't break them, so you still need the sword for those.

---

| | Before | Now |
|---|---|---|
| Normal shot | about 70% of a room | **0.8 s**, about 96 px (6 tiles) |
| With Far Shot (World 8) | 6 s, the whole room | **2.3 s**, about 276 px, just over half a room |

---

- Add sounds when enemies hit the player:

| What happens | Sound |
|---|---|
| An enemy hits you (1 heart) | a low thud |
| A heavy hit worth 2 hearts, like the Big Giant's stomp | a deeper, louder crunch |
| Your shield blocks the hit | a metal clang |
| You parry (shield raised just in time) | a bright ring |
| The Barrier Shield stops the hit | a quick sparkle of three notes |

Every enemy and boss attack makes these sounds, including arrows, fireballs, poison bottles and shockwaves. Spikes, lava and falls stay silent, since they aren't enemies.

**Turning them on or off:** there's a new **Sounds: On** button next to Music, or press **N**. The game remembers your choice. Sounds and music are separate, so you can play with sounds but no music, or the other way round. N can't be assigned to a move in the controls screen, the same as M.

---

- Add sounds when the player hits enemies:

| What your sword hits | Sound |
|---|---|
| A creature | a sharp swish |
| The hit that kills a creature | a swish with a soft pop |
| A shield or armour that blocks your sword (Skeleton Warriors and Soldiers from the front, the steel creatures, the Steel Bear, the Bone Warden) | a short metal clink, so you know to hit from behind or above |
| A boss | a heavier swish with a low thump |
| The blow that brings a boss to 0 HP | a big boom |
| Stone | a dull tap |
| A hidden wall breaking open | a gravel rumble |

Swinging at empty air makes no sound.

Hidden walls stay secret: they make the same tap as plain rock until the hit that breaks them, so the silent walls in World 9 still give no clue.

These sounds use the same **Sounds** button and **N** key as the sounds for enemies hitting you, so one switch turns all sound effects on or off, separately from the music.

---

Low Deep now has an Audio Assist mode, so a blind or low-vision player can play by ear.

**Turning it on:** press **F2**, or the **Audio Assist** button at the top (a screen reader can reach it with Tab). The game says "Audio Assist on" and the setting is remembered. It's off by default, so nothing changes for sighted players.

**What it says out loud** (using the computer's built-in voice):
- room names as you enter
- every message, such as pickups, heartshards, relics and locked doors
- character dialogue, line by line
- "Hit. 4 hearts left." when you're hurt, and "Blocked" or "Parry"
- the merchant's wares and prices, and rematch questions
- the death and win screens
- **F3** reads where you are: the room, your hearts, souls and potions, heartshards found, which ways you can exit, and whether a lantern or merchant is there.

**Warning sounds** (from the left or right speaker depending on where the thing is; headphones help):

| Sound | Meaning |
|---|---|
| Low tick | an enemy or boss nearby; it ticks faster as it gets closer |
| Buzz | spikes, lava or an armed spike trap ahead |
| Two falling notes | a drop ahead |
| Dull thud | you walked into a wall |
| Bright chime | an item, lantern or merchant nearby |
| Soft click | a ladder you can climb |

**Boss warnings:**
- **Big Giant:** a rising tone toward where his foot will land and "Stomp! Move!", then "Fury! Jump the shockwaves" with a click for each shockwave coming at you.
- **Gargoyle:** "Dive!"
- **Ashling:** "Leap!"

The 3 invisible heartshards and the hidden walls give no sound, so they stay secret for everyone.

The game picture is now hidden from screen readers so they don't get stuck on it. When Audio Assist is on, the screen reader also stops reading the pop-up messages, so you don't hear each one twice.

---

- Can I add Audio Assist on enemies speak through dialogue before attacking?

**What you hear:** the side, the creature's name and its line, in its own voice pitch. For example:
- "Left! Goblin: Stab you!"
- "Right! Bear: Grrraah!"
- "Above! Wasp: Bzzzt!"
- "Left! Steel Bear: Grrrooar!"

All 42 kinds of creature have their own line. Big ones speak deeper, goblins and imps squeak, and the Steel Bear is the deepest of all. Some creatures, such as slimes, worms, zombies and bees, have a line but never say it, because they hurt you by touch and have no wind-up.

**How it works:**
- **When:** each creature speaks once, as it starts a wind-up: raising a sword, crouching to pounce, drawing a bow, starting a spell. In a test with a real Large Leopard, the cry came about a quarter of a second before the hit landed. How much warning you get depends on the creature.
- **Interrupting:** a cry cuts off whatever is being read so it comes in time.
- **Several at once:** if a few creatures attack together, only the nearest one speaks. There's at most one cry every 0.7 seconds, so the lines don't pile up.
- **Boss warnings:** a cry never talks over one; "Stomp! Move!" and the rest always come through.
- **Nothing on screen changes,** and nothing is spoken when Audio Assist is off.

I also turned down the boss-defeat boom from the previous update a little. One of its tests failed now and then because the boom sometimes peaked just over the volume limit.
