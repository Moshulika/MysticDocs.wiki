# Configuring MysticTreasures

Updating from versions lower than 2.0 requires you to delete your MysticTreasures folder in order for the plugin to generate the new files correctly! If you don't do that, the plugin won't start correctly.

## Config

```yaml
settings:
  positive-sound: "ENTITY_PLAYER_LEVELUP"
  negative-sound: "BLOCK_ANVIL_BREAK"
  allow-pvp-near-treasure: false
  allow-flight-near-treasure: false
  allow-god-near-treasure: false
  allow-elytra-near-treasure: false
  disable-griefing-protection: false
  protection-radius: 50 #The radius in which the griefing protection works. ATTENTION! You should NOT set this to 0!
  min-players-online: 15 #Minimum players to have a chance to spawn a treasure
  protect-mobs-from-sun: true #Should zombies not set on fire from the sun?
  potion-effect-radius: 20 #How close you need to be to the treasure in order to be affected by the potion effects
  broadcast-to-all-worlds: false #Send the actionbar message to all the worlds. If multiple treasures are started only one treasure will appear in the actionbar.
  winner-cooldown: 1440 #How long in minutes, a treasure winner has to wait before claiming another treasure
  actionbar:
    enabled: true
    refresh: 2 #Refresh rate in ticks
  effects-particles: #You should change these only if they cause compatibility issues.
    dust: DUST
    wax_off: WAX_OFF
    soul: SOUL
    soul-fire-flame: SOUL_FIRE_FLAME
    warped-spore: WARPED_SPORE
    crit: CRIT
    lava: LAVA
    flame: FLAME
    treasure-spawn-particle: EXPLOSION
    treasure-fall-particle: CAMPFIRE_SIGNAL_SMOKE
    treasure-remove-particle: EXPLOSION_EMITTER
  updater: true
  bstats: true
```

## Treasure File

```yaml
treasure:
  default:
    world-name: "world"
    treasure-name: "Hidden Treasure"
    treasure-block: ENDER_CHEST
    treasure-particles: COMPOSTER
    treasure-animation: "protection" #none, spiral, orb, protection / Protection only works if 'require-all-mobs-dead' is 'true'
    fall-from-the-sky: true
    treasure-icon: EMERALD #Only if DecentHolograms or FancyHolograms is not installed
    require-all-mobs-dead: true #Can a player claim a treasure if they haven't defeated the mobs yet?
    flare-type: "many" #Options: none, few, many
    flare-particle: COMPOSTER
    fireworks: true #Spawn fireworks upon clicking the treasure
    max-treasure-distance: 15000 #Bypasses the border setting, if the border is 20k, and this is 15k, the max distance for the treasure will be 15k. Usefull for when you don't set your border
    delay: 200 #In ticks, the delay from the announcement that the treasure will spawn until it really spawns.
    chance-for-treasure: 20 #The chance to spawn a random treasure
    reward-all-players-who-participated: false #Reward all players who killed a treasure keeper?
    drop-items-on-ground: false #Only works when 'reward-all-players-who-participated' is false
    distance-from-player-to-spawn-mobs: 0 #0 To spawn when the treasure spawns, other value to spawn when the distance is achieved
    mob-wandering-distance: 40 #How far away the mobs can wander before being teleported back near the treasure
    enable-mob-tracker: true
    animate-mob-spawning: true #If distance-from-player-to-spawn-mobs is more than 0, play an animation to the mobs when they spawn?
    interval: 30 #Interval of time in minutes for a chance to spawn the treasure (ex. every 30mins you have 20% chance for the treasure to spawn)
    duration: 20 #The duration of the treasure before it despawns
    cooldown: 15 #Cooldown between treasures in minutes
    clicks-to-open: 1 #How many right clicks are required to open the treasure?
    dropped-item-name: "&6Treasure Loot"
    treasure-key:
      enabled: false
      item: TRIPWIRE_HOOK
      name: "&c&l&oTREASURE KEY"
      lore:
        - "&7&oOpen a treasure chest"
        - "&7&ousing this mysterious key"
    potion-effects:
      - "REGENERATION:1"
    mobs:
      zombie:
        entity-type: "ZOMBIE"
        mythic-mobs: false
        custom-name: "Bobby"
        range: "5-10"
        chance: 100
        max-health: 50
        potion-effects:
          - "REGENERATION:5"
        equipment:
          helmet:
            item: "DIAMOND_HELMET" #Set to 'none' to disable
            slot: "HEAD" #TYPES: HEAD, BODY, LEGS, FEET, HAND, OFF_HAND
            enchantments:
              - "PROTECTION:4"
          chest:
            item: "DIAMOND_CHESTPLATE" #Set to 'none' to disable
            slot: "BODY" #TYPES: HEAD, BODY, LEGS, FEET, HAND, OFF_HAND
            enchantments:
              - "PROTECTION:4"
          legs:
            item: "DIAMOND_LEGGINGS" #Set to 'none' to disable
            slot: "LEGS" #TYPES: HEAD, BODY, LEGS, FEET, HAND, OFF_HAND
            enchantments:
              - "PROTECTION:4"
          feet:
            item: "DIAMOND_BOOTS" #Set to 'none' to disable
            slot: "FEET" #TYPES: HEAD, BODY, LEGS, FEET, HAND, OFF_HAND
            enchantments:
              - "PROTECTION:4"
          hand:
            item: "DIAMOND_SWORD" #Set to 'none' to disable
            slot: "HAND" #TYPES: HEAD, BODY, LEGS, FEET, HAND, OFF_HAND
            enchantments:
              - "SHARPNESS:4"
          offhand:
            item: "DIAMOND_PICKAXE" #Set to 'none' to disable
            slot: "HEAD" #TYPES: HEAD, BODY, LEGS, FEET, HAND, OFF_HAND
            enchantments:
              - "EFFICIENCY:4"
        drops:
          diamonds:
            item: "DIAMOND"
            amount: "1-10"
            chance: 20
    item-rewards:
      diamond: #Can be any text, it doesn't count. It's a reward identifier.
        item: DIAMOND #Material name
        name: "&6&l&oREWARD #1" #THIS WON'T WORK WITH ITEMS ADDER DUE TO HOW THEY RECOGNISE ITEMS
        lore:                   #THIS WON'T WORK WITH ITEMS ADDER DUE TO HOW THEY RECOGNISE ITEMS
          - "&7&oHave fun with this reward!"
        amount: 1-10 #Between 1 and 10 diamonds
        chance: 40 #Percentage (60%)
      emerald: #Can be any text, it doesn't count. It's a reward identifier.
        item: EMERALD #Material name
        name: "&6&l&oREWARD #1"
        lore:
          - "&7&oHave fun with this reward!"
        amount: 1-10 #Between 1 and 10 diamonds
        chance: 100 #Percentage (60%)
    command-rewards:
      money:
        command: "eco give %player% 100"
        chance: 100
    spawn-to-certain-coords: false #Set to true if you want the treasure to spawn only at one of the coords in the list below
    spawn-coords: #Make sure to place valid coords - inside your world border
      - "101:100:55" #Coords to spawn to. Use ':' to sepparate X Y and Z
```

## Messages File

```yaml
messages:
  no-permission: "&6&lTreasure&e&lHunt &fYou don't have permission to use this command."
  wrong-command: "&6&lTreasure&e&lHunt &fWrong command! Run &6/hunt help &ffor more info."
  inexistent-world: "&6&lTreasure&e&lHunt &fHunts are not enabled in this world"
  inexistent-treasure: "&6&lTreasure&e&lHunt &fNo treasure found with this identifier"
  hunt-already-active: "&6&lTreasure&e&lHunt &fThere is already a hunt active in this world"
  hunt-not-active: "&6&lTreasure&e&lHunt &fThere is no hunt active at the moment"
  generating-treasure: "&6&lTreasure&e&lHunt &fis being generated.."
  treasure-generated: "&6&lTreasure&e&lHunt &fgenerated successfuly!"
  treasure-generated-confirmation: "&6&lTreasure&e&lHunt &fwas generated @ {world}, X: {x}, Z: {z}"
  hunt-stopped: "&6&lTreasure&e&lHunt &fYou stopped the treasure hunt"
  cannot-place-near-treasure: "&6&lTreasure&e&lHunt &fCan't place blocks near a treasure!"
  cannot-break-near-treasure: "&6&lTreasure&e&lHunt &fCan't break blocks near a treasure!"
  cannot-attack-near-treasure: "&6&lTreasure&e&lHunt &fCan't attack players near a treasure!"
  no-hunt-in-this-world: "&6&lTreasure&e&lHunt &fThere are no hunts in this world"
  full-inventory: "&6&lTreasure&e&lHunt &fYou have a full inventory, so you've dropped {amount} {item}"
  actionbar: "&8(&2❖&8) &fTreasure despawning in &7{time} &8| &7X: &f{x} &7Z: &f{z}"
  actionbar-all-mobs-dead: "&8(&2❖&8) &fAll the Treasure Keepers are dead! Go and open the treasure!"
  actionbar-mobs-remaining: "&8(&2❖&8) &fThere are still {remaining_mobs} Treasure Keepers alive!"
  actionbar-mobs-tracker: "&8(&2❖&8) &fA Treasure Keeper is located at &7X: &f{x}, &7Y: &f{z} &7Z: &f{z}"
  treasure-icon-text: "&8(&2❖&8) &aTreasure &7 | Click"
  winner-console: "&6&lTreasure&e&lHunt &f{player} has claimed the treasure @ X: {x}, Z: {z}"
  winner-message: "&6&lTreasure&e&lHunt &fSweet! The treasure is all yours"
  winner-cooldown: "&6&lTreasure&e&lHunt &fYou need to wait {time} before claiming another treasure"
  config-reload: "&6&lTreasure&e&lHunt &fConfig reloaded!"
  no-creative: "&6&lTreasure&e&lHunt &fYou can't break Treasures in Creative mode"
  participating: "&6&lTreasure&e&lHunt &fYou are now participating in this TreasureHunt!"
  participating-cleared-mobs: "&6&lTreasure&e&lHunt &fYou killed all the Treasure Keepers! The reward is all yours!"
  player-not-found: "&6&lTreasure&e&lHunt &fThis player is not online!"
  world-not-found: "&6&lTreasure&e&lHunt &fThis world doesn't exist!"
  cooldown-reset: "&6&lTreasure&e&lHunt &fYou successfully reset the player's cooldown!"
  remaining-clicks: "&6&lTreasure&e&lHunt &fKeep on clicking! ({current_clicks}/{needed_clicks})"
  no-key: "&6&lTreasure&e&lHunt &fThis treasure requires a key!"
  not-number: "&6&lTreasure&e&lHunt &fYou need to enter a number!"
  received-key: "&6&lTreasure&e&lHunt &fYou received a treasure key!"
  treasure-locked: "&c&lLOCKED"
  treasure-unlocked: "&a&lUNLOCKED"
  active-hunts-menu:
    title: "Active Hunts"
    item: "CHEST"
    name: "&a&l&o%treasure_name%"
    lore:
      - ""
      - "  &a⏰ &fRemaining time: &a%time%"
      - "  &a⛨ &fTreasure Keepers: &a%keepers%"
      - "  &a➷ &fX: &a%x%&f, Y: &a%y%"
      - "  &a🗺 &fWorld: &a%world%"
      - "  &a⚔ &fParticipants: &a%participants%"
      - "  &a🔑 &fRequires key: &a%key%"
      - ""
  winner-broadcast:
    - ""
    - "&6&lTreasure &e&lHunt"
    - ""
    - "&fThe mysterious treasure was found by"
    - "&6{player}"
    - "&fCongratulations, adventurer!"
    - ""
  announce-treasure:
    - ""
    - "&6&lTreasure &e&lHunt"
    - ""
    - "&fA {alias} is rumored to appear!"
    - "&fX: &7{x} &fZ: &7{z}"
    - "&fGood luck finding it!"
    - ""
    - "&7&o((Tip: The treasure will spawn soon))"
    - ""
  treasure-hologram:
    - "&6&l{alias}"
    - "&fStatus: {status}"
    - ""
    - "&fDespawning in {time}"
    - "&fThere are {remaining_mobs} Treasure Keepers"
    - "&fstill alive"
    - "&fClick to open"
    - "#ICON: EMERALD"
  hunt-message:
    - ""
    - "&6&lTreasure &e&lHunt"
    - ""
    - "&fA {alias} has just emerged!"
    - "&fX: &7{x} &fZ: &7{z}"
    - "&fLet the hunt begin!"
    - ""
    - "&7&o((Tip: The treasure will dissapear in {duration} minutes))"
    - ""
  need-to-kill-all-mobs:
    - ""
    - "&6&lTreasure&e&lHunt &fThe treasure is protected by a magic spell!"
    - "&6&lTreasure&e&lHunt &fGet rid of the Treasure Keepers in order to claim it's belongings!"
    - ""
```
