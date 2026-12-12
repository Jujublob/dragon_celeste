# ContentDB listing — paste-ready fields

Values for https://content.luanti.org/packages/Jujublob/dragon_celeste/ (Edit → Details).
Current CDB values that must change are flagged with **[FIX]**.

## Title

**[FIX]** current: "Dragon Celeste"

```
Celestial Dragon
```

## Short description (must be English)

**[FIX]** current: "Ajoute un Dragon Surpuissant"

```
Adds a powerful Celestial Dragon boss that drops scales used to craft endgame celestial gear.
```

## License (code)

**[FIX]** current: "Other (Free/Open)"

```
MIT
```

## Media license

**[FIX]** current: empty

```
CC BY-SA 3.0
```

All media in this mod is now covered by CC BY-SA 3.0 or MIT (see `LICENSE.txt`).
CC BY-SA 3.0 is the most restrictive media license, per the reviewer's instruction.

## Long description

**[FIX]** current version still credits "stujones11 & TenPlus1 (3d_armor)" — replace the
whole field with the text below.

```markdown
# Celestial Dragon (`dragon_celeste`)

A Luanti mod that adds a rare and extremely powerful boss: the
**Celestial Dragon**. It never attacks first, but killing one rewards you with
the best endgame gear in the game.

## Features

* **Celestial Dragon** – a flying boss with a lot of HP that only retaliates
  when attacked. It does *not* hunt other mobs by default, so it will not wipe
  out the monsters of your world.
* **Celestial Scales** – dropped on death, used to craft the gear below.
* **Celestial Sword** – huge damage, very high durability, glowing particle trail.
* **Celestial Pickaxe** – near-instant mining in a 3x3 area, with protection checks.
* **Celestial Armour** – a full set gives near-immunity and reflects part of the
  damage back to the attacker.
* **Boost Crystal** – a timed anti-gravity + speed boost with a cooldown.
* **Star Flowers** – rare glowing flowers found in grassland and snowy biomes.
  They heal / tame dragons and are used to craft **Celestite**.
* **Dragon Egg** – place it on a Celestite block to hatch your own dragon.

## Progression

1. Find **Star Flowers** in grassland or snowy biomes.
2. Craft a **Celestite Block** (8 Star Flowers + 1 Diamond Block).
3. Fight a wild dragon, or hatch one from an egg placed on Celestite.
4. Craft the Celestial armour and sword from the **Scales** it drops.

## Dependencies

Required: `default`, `mobs` (Mobs Redo), `3d_armor` — Optional: `moreores`

## Settings

Everything is configurable in *Settings → All settings → Mods → dragon_celeste*
(natural spawn on/off, spawn rarity, sword damage, armour defence, boost
duration, whether dragons attack monsters).

## Translations

English is the source language. French is included (`locale/dragon_celeste.fr.tr`).
All in-game messages use the Luanti translation API (`core.get_translator()`).
Pull requests with new translations are welcome.

## License

Code: MIT. Media: CC BY-SA 3.0 (see `LICENSE.txt` in the repository for the
full breakdown and attributions).

Credits:
- Dragon model and textures: ElCeejo ([Draconis](https://github.com/ElCeejo/draconis), MIT), adapted by Jujublob
- Dragon egg 3D model and texture: TNT42.dev ([Oeuf-3D](https://github.com/TNT25190/Oeuf-3D), MIT)
- Armour textures: davidthecreator ([3d_armor](https://github.com/stujones11/minetest-3d_armor), CC BY-SA 3.0), recoloured by Jujublob
- Everything else: Jujublob (CC BY-SA 3.0)
```

## Dev state

**[FIX]** current: WIP → set to **Beta** (or Stable) before submitting for review.
