# Changelog

Changes of the NexusSeasons plugin. The API jars in the [releases](https://github.com/TDSTOS/NexusSeasons-API/releases)
only change when a version changes the API classes; 1.0.1 did not, so `nexusseasons-api-1.0.0.jar` is still current.

## 1.0.1

To update, replace the jar and restart the server. Your config, language and template files stay as they are; new
texts come from the jar until you add them to your own language file. The API is unchanged (API version 1).

### Templates

- A bundled template (`classic-smp`, `hardcore-season`, `speedrun-server`) that is missing from `seasons/` is now
  added at startup even when the folder already exists, for example when you created it yourself before the first
  start. Before, the templates were only written into a new folder. Existing files are never overwritten. A template
  you deleted comes back at the next start; to keep it out, rename it to `_<name>.yml` (files starting with `_` are not
  loaded and count as present). The console says which templates were added.

### Eras

- `/nseasons era next` during a running era change now waits and runs as soon as the change is done, instead of
  answering "try again in a moment". The sender gets "queued" right away and the result later. It counts from the era
  that applies by then, so two quick `era next` move on two eras. At most one command waits; a third gets "already
  queued". If the running change hangs for more than 120 seconds, or the plugin stops, the waiting command is dropped
  with a message. A restart forgets it. The audit log has `era.queued` and, when dropped, `era.queue-dropped`. The
  dashboard button and `era set` still refuse during a change: they confirm one fixed step.

### Discord webhooks

- `season-end` has the new placeholder `{reason}`: the reason from `/nseasons end [reason]`, empty without one. The
  bundled `webhooks.yml` shows it on its own line under the description; an existing file keeps its text, add
  `{reason}` there to use it.

### Gates

- `potion-cap`: Instant Health and Instant Damage above the cap are now lowered to the allowed level instead of being
  dropped. This covers drinking, splash potions and lingering clouds (tipped arrows were already capped). Other effects
  of the same potion now work as usual. A potion with only forbidden instant effects (cap `0`) is still not drunk and
  stays in the hand.
- World border: if a border that the plugin was still moving is reset or stopped with the vanilla `/worldborder`
  command, the next era change plans it again from its real size (growing on its own, shrinking still only after
  `/nseasons border apply`). Before, the plugin kept counting on the old movement and the border stayed where it was
  until `/nseasons border apply all`.

### Simulation

- `/nseasons simulate` now fills in the placeholders of era actions (`{season}`, `{era}`, `{previous_era}` ...) the
  same way the real era change does, so the preview shows the final text. `{season_id}` is filled in when a running
  or prepared season uses the simulated template; otherwise it stays as it is, because the number is only fixed when
  the season starts.
- The hint that two border targets probably mean the same world (`overworld` and `world`, `nether` and
  `world_nether` ...) now uses the real world names: the loaded worlds, or `level-name` from `server.properties`
  (for example `survival`, `survival_nether`). Before, it only knew the default names `world`, `world_nether` and
  `world_the_end`. It shows when templates are loaded or reloaded and in `/nseasons simulate`.

### Quotas

- A stack of copies with the same serial number in a full inventory is now split right away: the original stays in
  its slot and the marked copies drop at the player's feet (for a container: at the feet of the player who opened
  it). Before, the stack stayed whole until a later scan found a free slot. The dropped stack does not despawn, cannot
  burn and mobs do not pick it up. Admins get the usual duplicate notice; the `quota.duplicate` audit entry names the
  drop position and has `"dropped": true`. If there is no block below the player (for example flying over the End
  void or a void world, or standing on the edge of a block over the void), or another plugin stops the drop, nothing
  changes and a later scan tries again.

### Reset

- `reset.keep-in-world` on Linux and macOS: a symbolic link in a kept entry, or the entry itself as a link (for
  example `datapacks` linked to a shared datapack folder), is now copied into the new world folder as a link. Its
  target is never followed or touched. Before, any link refused the world step. Junctions and Windows links are still
  refused before anything changes, and so is an entry that lies behind a link.
- The dry run of `/nseasons end` now warns when the Nether and/or the End are reset but the main world stays: they
  come back with the same seed and the same terrain (Paper 26.x: the seed of the main world; up to Paper 1.21.x: when
  `level-seed` is set). The warning is translated (English and German) like the rest of the dry run.

### API

- `SeasonEraChangeEvent` can now come twice in a row with cause `COMMAND` when a second `/nseasons era next` waited
  for the first (see Eras). Signatures are unchanged.
- Folia: `SeasonGateBlockEvent` no longer comes on every tick a player stands in a locked portal. It comes when they
  step in and then at most once per second while they stay; in between, the last answer counts (a cancelled event
  keeps letting the player through). Riders of a vehicle in the portal are handled the same way. Paper is unchanged.

## 1.0.0

First release.

### Seasons and eras

- A season runs through eras in order. Each era decides what players may do, which items are capped server-wide and
  how much ore, chest loot, mob drops and XP drop.
- The next era starts on its own when its condition is met: time since the era began (`after`), a date (`at`), a
  killed boss (`boss-killed`), the first player with an advancement (`first-advancement`), an external goal
  (`external`, completed by command or API), a NexusLiveOps campaign (`liveops-goal`), or an admin command.
  Conditions combine with `any` and `all`.
- Actions on entering an era: broadcast, title, sound, console command and Discord webhook. Each action runs at most
  once, also when the server crashes during the change.
- Boss bar countdown in the last 24 hours before a timed era change.
- A restart keeps the era, quotas, serial numbers and the countdown.

### Gates

- Seven gate types per era: `dimension`, `craft`, `equip`, `use`, `enchant-cap`, `potion-cap` and `boss`, plus
  personal conditions (`requires`: advancement, playtime, permission).
- The dimension gate covers portals, ender pearls, boats, minecarts, mounts, items and mobs in portals and `/tp`. A
  guard sends players in a locked dimension back, which also covers Folia.
- A locked end portal puts the player on the portal frame instead of letting them fall into the lava below.
- Locked items are never deleted. Armor that may no longer be worn goes to the inventory, the ender chest or the
  ground.
- World border per era and world. It grows on its own when an era starts and only shrinks on an admin command.
- Bypass permissions per gate (`nexusseasons.bypass.<gate>`) and for all gates (`nexusseasons.bypass.*`).

### Quotas

- Server-wide limits for rare items, for example 5 elytra per season. Counted are crafting, chest loot, item frames,
  mob drops and trades.
- Every copy gets a serial number and a lore line. Duplicated serial numbers are found and reported to admins;
  nothing is deleted.
- Optional `release-on-destroy`: a destroyed copy frees its slot. Off by default.
- `/nseasons quota <id> info|add|release` and `/nseasons serial <number>`.

### Rates and catch-up bonus

- Rates per era for ore, chest loot, mob drops and XP, with per-item and per-source entries and remove lists. Placed
  ore blocks and quota items never get a rate.
- Catch-up bonus for players who join late, limited by playtime or an advancement.

### Archive and reset

- `/nseasons end` shows a dry run, archives the season and stops the server. Worlds and player data are moved to the
  archive or deleted on the next start, before any world loads, offline players included.
- Paper 26.x world layout (dimensions and player data inside the main world) is supported.
- Reset adapters for EssentialsX homes and Vault balances, plus your own console commands. A failed step keeps the
  new season in `PREPARING` until an admin retries or skips it.
- Season archive with eras, quota holders and a hall of fame (`/nseasons archive`).

### Screens and admin tools

- Player overview with eras, countdown, what opens next, quotas and missing personal conditions: a dialog on servers
  with Paper's dialog API (tested on Paper 1.21.11 and 26.1.2 and Folia 1.21.11), a chest GUI otherwise or with
  `gui.mode: chest`. Paper 1.21.6 has no dialog API; on Paper 1.21.7 the dialog API lacks `Audience.closeDialog`,
  so NexusSeasons uses the chest GUI there and says why in an info line at startup.
- Admin dashboard with status, quotas, recent audit entries and buttons for the next era and the season end.
- `/nseasons simulate` shows what an era change would do without changing anything, also for a template without a
  running season.
- Audit log of every admin action and state change. `/nseasons reload` validates every file first and keeps the
  running configuration if something is wrong.
- RCON only receives what is sent right away. Commands that answer later (such as `quota <id> info`, `archive`
  and the dry run of `end`) send RCON a short note; the full answer appears in the server console, headed by
  `/nseasons <command> by <name>:`.

### Integrations

- PlaceholderAPI placeholders (`%nexusseasons_...%`), see [docs/placeholders.md](docs/placeholders.md).
- Discord webhooks for era changes, season start and end, reset results and quotas, with retry on rate limits.
- Public API (`nexusseasons-api-1.0.0.jar`) with queries and four events, see the [README](README.md). The jar is on
  the releases page of https://github.com/TDSTOS/NexusSeasons-API.
- NexusLiveOps 1.0.0: a community campaign can start the next era.
- bStats with a few custom charts (template, season state, database, screen type, integrations, webhook, reset mode).
  No player names are sent. Turn it off in `plugins/bStats/config.yml`.

### Platforms and storage

- Paper and Folia 1.21.4 to 26.x (Java 21 for 1.21.x, Java 25 for 26.x; the plugin is built for Java 21). Tested
  with bots on Paper 1.21.4, 1.21.6, 1.21.7, 1.21.11 and 26.1.2 and Folia 1.21.11; Paper 26.3 only from the console.
- Reset adapters tested with EssentialsX 2.21.0 (Paper 1.21.4) and 2.22.0 (Paper 1.21.11), each with Vault 1.7.3 and
  the EssentialsX economy.
- SQLite by default, MySQL or MariaDB optional.
- English and German messages.
- Three season templates: `classic-smp`, `hardcore-season` and `speedrun-server`
  (see [docs/templates.md](docs/templates.md)). In
  `classic-smp` the adapters for EssentialsX homes and Vault balances are commented out; turn them on only when the
  plugin is installed.

### Known limitations

- Not tested: Paper 1.21.5, 1.21.8 to 1.21.10 and 26.2, Folia 26.x with players, Linux servers, and the reset adapters with
  CMI or other economy plugins. MySQL and MariaDB are only tested against an in-memory database (H2) in
  MariaDB mode, not against a running database server.
- Placeholders were tested in the TAB player list, not in a sidebar scoreboard.
