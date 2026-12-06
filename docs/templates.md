# Season templates

NexusSeasons comes with three seasons you can start right away. They are in `plugins/NexusSeasons/seasons/` after the first
start:

| Template | Made for | Length |
|---|---|---|
| `classic-smp` | a normal survival server that wants the Nether, the End and elytra to mean something again | about ten days until the End, then as long as you like |
| `hardcore-season` | a tough server: small world, low rates, no totems, the End only after the Wither | about two to four weeks |
| `speedrun-server` | an event where the whole server races to the dragon | a few hours |

Each file explains every option in its header, so you can copy one, rename it and change it. The file name is the
template id. Files that start with `_` are skipped, which is handy for drafts. Since 1.0.1 a bundled template that is
missing from the folder is added again at the next start; existing files are never overwritten. To keep one out, rename
it to `_<name>.yml`.

## Getting started

```text
/nseasons start classic-smp
/nseasons confirm
/nseasons border apply all
/nseasons confirm
```

Both commands wait for `/nseasons confirm` (within 30 seconds). Run `border apply all` once after the start: a fresh
world has the vanilla border (59,999,968 blocks), so the first border of every world is smaller, and NexusSeasons only
grows borders on its own. A border that is smaller than the current one waits for `/nseasons border apply` and then
shrinks over `gates.border-shrink` (1 minute by default). That includes the first border of a world that only gets one
in a later era: in `classic-smp` and `hardcore-season` the Nether gets its first border (1,000) in Era II, so run
`/nseasons border apply all` again when Era II starts. Borders that are larger than the current one grow by themselves
when an era starts (over 5 minutes by default, `gates.border-grow` in `config.yml`).

To see what the next era changes before it happens:

```text
/nseasons simulate <era>                          for the running season
/nseasons simulate <template> <from-era> <to-era> works without a running season
```

The simulation lists every gate that opens or closes, borders, quotas, rate changes and the actions that will run,
with their placeholders filled in (`{season_id}` only when a running or prepared season uses the template).
It only reads; your season stays as it is.

A few rules hold for all three:

- An era only has the gates and rates listed in it. Nothing carries over, so an era without a `rates` block drops
  everything as in vanilla. Borders do carry over until an era sets a new size.
- Locked items are never deleted. Players keep them and can use them once the era allows it.
- Quota items get a serial number and never get a rate or catch-up bonus.
- `/nseasons era next` moves on at any time, even when the condition is not met yet.

## Classic SMP (`classic-smp`)

The Overworld first, the Nether after three days, the End after a week or a community goal, and a finale that you
start yourself.

| Era | How long | Locked | Border (diameter) | On start |
|---|---|---|---|---|
| Era I – Stone Age | 3 days (or earlier with `era next`) | Nether and End; diamond and netherite armor; Protection above II, Sharpness above III, Mending | Overworld 3,000 | – |
| Era II – Nether | up to 7 days, or until the goal `wither-hunt` is completed | End; netherite armor; Protection above III, Mending; summoning the Wither | Overworld 6,000, Nether 1,000 | broadcast, Discord post* |
| Era III – End | until an admin runs `era next` | netherite armor; to enter the End, a player needs the advancement "Into Fire" (a blaze rod) | Overworld 10,000, Nether 2,000 | – |
| Finale | until you end the season | nothing | Overworld grows to 20,000 over 30 minutes | broadcast |

\* Only when Discord webhooks are set up in `webhooks.yml` (they are off by default). Once they are on, every era
change is posted by the event `era-change` (on by default), not only this one. The on-enter action in the template
only sends something if you switch that event off.

The `wither-hunt` goal is an external condition: an admin completes it with
`/nseasons condition complete wither-hunt`, or another plugin does through the NexusSeasons API. The file also shows
how to use a NexusLiveOps campaign instead (commented out).

**Quotas** (from Era III to the end of the season):

| Quota | Item | Server-wide limit | When a copy is destroyed |
|---|---|---|---|
| `elytra` | Elytra | 5 | the slot is freed (lava, fire, cactus, explosion, lightning, void, despawn), so at most 5 exist at a time |
| `dragon-egg` | Dragon Egg | 1 | the slot stays used |

**Rates:**

| Era | Ore | Chest loot | Mob drops | XP |
|---|---|---|---|---|
| I | 0.75× | 0.75× | vanilla | vanilla |
| II | vanilla | vanilla, no netherite upgrade templates | vanilla | vanilla |
| III | vanilla | vanilla, no netherite upgrade templates | vanilla | vanilla |
| Finale | vanilla | vanilla | vanilla | vanilla |

**Catch-up bonus:** players who join for the first time in Era II or later get 1.5× ore and 1.5× XP for 6 hours of
playtime, or until they get "Into Fire", whichever comes first.

**Reset** (`/nseasons end`): the Overworld, Nether and End move to the archive, and the inventories, ender chests,
advancements and statistics of all players are reset, offline players included. Homes and balances are not touched:
the adapters `essentials-homes` (deletes every EssentialsX home) and `vault-balance` (sets every Vault balance to 0)
are in the file but commented out. To use them, remove the `#` in front of `adapters:` and in front of each step you
want. Only turn on a step whose plugin is installed: without EssentialsX, or without Vault and an economy plugin, that
step fails after the restart and the new season waits in `PREPARING` until you run
`/nseasons reset skip adapter:essentials-homes` (or `adapter:vault-balance`).

## Hardcore Season (`hardcore-season`)

A small world, low rates and no totems at first. The Nether opens after five days, the End only after a week in the
Nether and a dead Wither, the finale after the dragon or two weeks. Era I also sets the difficulty to hard.

| Era | How long | Locked | Border (diameter) | On start |
|---|---|---|---|---|
| Era I – First Nights | 5 days (or earlier with `era next`) | Nether and End; diamond and netherite armor; totems; Protection above I, Sharpness above II, Mending; Strength above I | Overworld 2,000 | `difficulty hard`, title |
| Era II – Burning Depths | at least 7 days, and someone must kill the Wither during this era | End; crafting or upgrading anything netherite; netherite armor; totems; Protection above II, Mending; Strength above I | Overworld 4,000, Nether 1,000 | broadcast, sound |
| Era III – The End | until the Ender Dragon dies, at most 14 days | netherite armor; to enter the End a player needs "Into Fire"; to wear an elytra a player needs 10 hours of playtime | Overworld 6,000, Nether 1,500 | title, sound, broadcast |
| Final Era – Last Stand | until you end the season | nothing | Overworld grows to 10,000 over 1 hour | broadcast, Discord post* |

\* Only when Discord webhooks are set up in `webhooks.yml` (they are off by default). Once they are on, every era
change is posted by the event `era-change` (on by default), not only this one. The on-enter action in the template
only sends something if you switch that event off.

**Quotas:**

| Quota | Item | Server-wide limit | From | When a copy is destroyed |
|---|---|---|---|---|
| `trident` | Trident | 5 | Era I | the slot is freed when a numbered trident breaks from wear or is destroyed (lava, fire, cactus, explosion, lightning, despawn, the void, also a thrown trident in the void) |
| `elytra` | Elytra | 3 | Era III | the slot stays used |

**Rates:**

| Era | Ore | Chest loot | Mob drops | XP |
|---|---|---|---|---|
| I | 0.5× | 0.5×, no enchanted golden apples | vanilla | 0.75× |
| II | 0.75× | 0.75×, no enchanted golden apples | vanilla | 0.75× |
| III and Last Stand | vanilla | vanilla | vanilla | vanilla |

**Catch-up bonus:** none.

**Reset:** the three worlds and all player data move to the archive, so you can still look at the old worlds.
Homes and balances are not touched; add an `adapters` block if you use EssentialsX or Vault.

## Speedrun Server (`speedrun-server`)

The whole server races through the game in a few hours. Every stage opens early when someone reaches a goal, and the
first two also open on a timer so nobody gets stuck.

| Stage | How long | Locked | Border (diameter) | On start |
|---|---|---|---|---|
| Stage 1 – Overworld | 1 hour, or from minute 20 as soon as anyone has made obsidian ("Ice Bucket Challenge") | Nether and End | Overworld 6,000, enough for the first ring of strongholds (set with `border apply all` at the start; it shrinks from the vanilla border over `gates.border-shrink`, 1 minute by default) | title, sound |
| Stage 2 – Nether | 2 hours, or as soon as anyone follows an eye of ender ("Eye Spy") during this stage | End | unchanged | title, broadcast |
| Stage 3 – The End | until the Ender Dragon dies (no timer) | nothing | unchanged | title, sound |
| Victory | until you end the season | nothing | unchanged | title, broadcast, console message |

**Quota:** `dragon-egg`, one Dragon Egg, from Stage 3.

**Rates:**

| Stage | Ore | Chest loot | Mob drops | XP |
|---|---|---|---|---|
| 1 | 2× | 1.5× | Endermen 2×, everything else vanilla | 1.5× |
| 2 | 2× | 1.5× | 1.5×, Blazes and Endermen 2× | 2× |
| 3 and Victory | vanilla | vanilla | vanilla | vanilla |

**Catch-up bonus:** players who join for the first time in Stage 2 or later get 1.5× ore and 1.5× mob drops for 30
minutes of playtime.

**Reset:** the three worlds and all player data are deleted for good, which suits short events that would fill the
disk with old worlds. The statistics of every player still go to the archive. Change `mode: delete` to
`mode: archive` to keep the old worlds.

## Resetting a season

All three templates end with a reset when you run `/nseasons end`.

**Back up your server before the first `/nseasons end`:** the worlds, the `plugins` folder and the data of your
economy and Essentials plugins. `mode: delete` (in `speedrun-server`) and the adapters (commented out in
`classic-smp`) cannot be undone. The archive keeps the season results and, with `mode: archive`, the old worlds and player data, but no homes
and no balances.

1. NexusSeasons shows a dry run with every step and asks you to confirm.
2. The season is archived, a countdown runs (60 seconds by default, `reset.shutdown-countdown`), everyone is kicked
   and the server stops. Start it again yourself, or let your host do it.
3. On the next start the worlds and player data are moved or deleted before any world loads. Each new world keeps its
   datapacks and `paper-world.yml` (`reset.keep-in-world`), and the new main world gets the seed from `level-seed` in
   `server.properties` (empty means a new random seed).
4. Once all plugins are enabled, the adapters and commands run. The new season then waits in `PREPARING` until you
   start it.

Quotas, serial numbers and the audit log of the old season stay in the database. The archive is in
`plugins/NexusSeasons/archive/`.
