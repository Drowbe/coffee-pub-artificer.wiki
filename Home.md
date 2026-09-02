# Coffee Pub Artificer

**Audience:** anyone arriving at this wiki

Artificer adds gathering, recipes and crafting to a D&D 5e world in Foundry VTT. Players forage a scene
for raw components — herbs, ores, gems, creature parts, essences — and work what they find into potions,
poisons, food, materials and gear at a crafting station. A GM configures which components a scene yields
and how hard they are to find, and can author new components, recipes and even new crafting processes
without writing code.

![The Artificer crafting station](https://raw.githubusercontent.com/Drowbe/coffee-pub-artificer/main/documentation/assets/artificer-crafting-station.webp)

It requires [Coffee Pub Blacksmith](https://github.com/Drowbe/coffee-pub-blacksmith/wiki), which owns the
menubar Artificer lives in, the chat cards it posts, the pins it drops on the map, and the scene
information it reads.

## Start here

- **[Getting started](userguide-getting-started)** — the first five minutes: give a scene a
  habitat, forage, harvest, craft. Start here.

Then, by what you are doing:

- **[Crafting](userguide-crafting)** — the bench, processes, and what success and failure produce.
- **[Recipes and blueprints](userguide-recipes)** — reading, writing and importing them.
- **[Gathering and harvesting](userguide-gathering)** — scene setup and the discovery loop.
- **[Authoring content](userguide-authoring-content)** — your own components, tools and processes.
- **[Skills and perks](userguide-skills)** — crafting skills, and what is not built yet.
- **[Settings](userguide-settings)** — compendiums, rulesets, and the lookup-order trap.

## How it is built

For changing Artificer, or for another module that has to work alongside it.

- **[Artificer](architecture-artificer)** — the map: how the module is put together and why.
- **[Overview](architecture-overview)** — the crafting model, and how types, families and traits relate.
- **[Gathering](architecture-gathering)** — the discovery and harvest loop.
- **[Skills](architecture-skills)** — how character skills map onto crafting and gathering.
- **[Recipe journal cover](architecture-recipe-journal-cover)** — how a recipe journal renders.

## Elsewhere

- **[Blacksmith wiki](https://github.com/Drowbe/coffee-pub-blacksmith/wiki)** — the hub's API reference.
  Anything Artificer consumes is documented there rather than repeated here.
