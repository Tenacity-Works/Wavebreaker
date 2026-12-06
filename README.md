# Wavebreaker

**A fantasy action-survival roguelite by TenacityWorks.** Nine champions, forty-five signature runes, and eight 15-minute stages—from Court of the Prince to the final battlefield of The Pantheon.

## Play

- **[Official website](https://tenacity-works.github.io/Wavebreaker/)** — champions, rune awakenings, stages, screenshots, controls, and recent development updates.
- **[Windows downloads and release notes](https://github.com/Tenacity-Works/Wavebreaker/releases/latest)** — download the playable ZIP, extract all files, and launch `Wavebreaker.exe`. No Unity installation required.
- **[Play in your browser on itch.io](https://tenacityworks.itch.io/wavebreaker)** — browser uploads and Windows releases may contain different update sets; see each build’s notes.

## Latest development build — 6 December 2026

**[Download the latest Windows playtest](https://github.com/Tenacity-Works/Wavebreaker/releases/download/v0.1.2/Wavebreaker-Windows-Development-2026-12-06.zip)** — extract all files and launch `Wavebreaker.exe`. This is an additional download on the existing v0.1.2 entry; no new release or tag was created.

- **Eight stages**, including The Mansion and the final, hardest stage, The Pantheon, with additional miniboss pressure.
- Base movement speed: **2.7 units/s**, or **3 units/s for Chiori**.
- Bomb, magnet and ice cream pickups are **25% smaller** and expire after **30 seconds of gameplay**.
- Court trees, rocks and ruins have grounded collision footprints for players and enemies, while archway openings stay clear.
- Health Regen upgrades: **0.10 / 0.125 / 0.15 / 0.20 HP/s** at Common / Rare / Epic / Mythical rarity.
- Validation: 271 offline collision assertions and four regen scaling checks passed; Windows compilation/build and ZIP integrity passed. Native gameplay and the full regression suite were not rerun. The itch.io browser upload is unchanged.
- ZIP SHA-256: `62a9d72771e996e7d3b0f0224a859a6685e4063c800672e32a4c0a5517aeaf23`.

## Previous Carmilla development playtest - 3 December 2026

**[Download the Carmilla Windows playtest](https://github.com/Tenacity-Works/Wavebreaker/releases/download/v0.1.2/Wavebreaker-Windows-Carmilla-Playtest.zip)** - extract all files and launch `Wavebreaker.exe`. This development ZIP is attached to the existing v0.1.2 entry. No new release or tag was created; the original v0.1.2 ZIP remains available.

- **Carmilla**, the ninth champion: bite lifesteal, Eternal Hunger, five exclusive runes and an evolving, body-centered Court of the Blood Moon. Her bats flap and fly independently inside the translucent ultimate.
- Bite overhealing evolves her court at 10 / 30 / 60 / 120 max-health bars. Final evolution deals 200% Damage/s and causes enemies inside to take 10% more damage.
- **Infernal Mountains** now has boiling pools, rolling bubbles, surging lava jets and falling droplets; lava-stream endings have natural cooled banks.
- Validation: 63 Carmilla combat assertions, 13 flying-bat checks and 11 volcano-motion checks passed. Windows build and ZIP integrity passed; no full regression or native gameplay retest.
- SHA-256: `18ffa30fa3f046925a4e4866fd1c21e977828bb143066e4dbedab2d9fb58eb83`. The itch.io browser upload has not been refreshed.

### Previous development updates · 1 December 2026

- Court regular ranged enemies fire every **4 seconds**; Forest shamans fire **5 projectiles every 4 seconds**. Both pause their firing cooldowns outside camera view. Boss patterns are unchanged.
- **Infernal Mountains** adds a sixth stage with lava streams, geysers, burnt trees, and magma enemies.
- Defeat Mourning Hollow to unlock **Tier III power-ups**: attribute ranks 11–15 and a second purchasable Revival. Rerolls remain capped at 10.
- Chiori’s Final Slash crosses obstacles and grants **1.25 seconds** of protection after the blink. Petalwake deals **45% basic attack damage per second**.
- Elys has new ultimate splash artwork.

### Earlier updates

- Mourning Hollow: tombstones, dead trees, skeletons, zombies, necromancers, bone beasts, and frequent minibosses.
- Refreshed champion artwork, Court terrain improvements, visible protective shields, and better-aligned auras.
- A 3-second ultimate recast cooldown for every champion; press R during gameplay to toggle ultimate splash animations.
- Caraxx’s ultimate strikes 2.5 times per second at base Attack Speed. Danny’s ultimate damage ramp is capped at +45%.
- Chiori’s cursor-directed, 200-degree sweep stays centered on her body while moving. Final Slash provides protection and defers XP until its effect finishes.
- Five Hypothermia orbs for Cyrene, 0.20 Mana per Frostbite with Rime Conduit, and Radiant Presence ticks every 0.25 seconds.
- Smoother magnet XP collection, gentler Tier II prices, +7.5 Common Damage upgrades, and Tab stats during level-up and rune choices.

The latest development ZIP above includes these changes. Numbered releases and the separately uploaded itch.io browser version may contain older update sets.

## Default controls

| Input | Action |
| --- | --- |
| WASD | Move |
| Left Mouse | Aim / attack; hold for Danny’s lightning |
| Right Mouse | Chiori dash |
| E | Ultimate at full Mana; 3-second recast cooldown |
| F | Toggle Auto-Aim |
| R | Toggle ultimate splash skipping during gameplay / reroll during choices |
| Tab | Toggle stats and ultimate details, including during upgrade choices |
| 1 / 2 / 3 | Choose an upgrade or rune |
| M / Escape | Map / pause or back |
| N / F11 | Mute / Windows fullscreen |

## About this repository

This public repository hosts the promotional website in `docs/` and playable release downloads. The Unity project and editable game assets are maintained separately in a private repository.
