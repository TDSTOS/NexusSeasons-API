# NexusSeasons server guide

Seasons for Paper and Folia survival servers. You split a season into eras. Each era decides what players may do:
which dimensions are open, which items can be crafted, worn or used, how high enchantments and potions go, how many
copies of a rare item may exist on the whole server, and how much ores, chests and mobs drop. The next era starts
after a set time, at a date, when a boss dies, when the community reaches a goal or when an admin says so. At the end
of the season NexusSeasons archives the results and resets worlds and player data, offline players included.

This guide is for server owners and admins. The bundled templates are described in [templates.md](templates.md), all
placeholders in [placeholders.md](placeholders.md). Plugin developers find the Java API in the
[README of this repository](../README.md). What changed in each version: [changelog](../CHANGELOG.md).
Questions or problems: [Discord](https://discord.gg/6bY6Vw78Ke).

## Contents

- [What it does](#what-it-does)
- [Requirements](#requirements)
- [Tested platforms](#tested-platforms)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Concepts](#concepts)
- [Commands](#commands)
- [Permissions](#permissions)
- [Season templates](#season-templates)
- [Season end and reset](#season-end-and-reset)
- [Player overview and admin dashboard](#player-overview-and-admin-dashboard)
- [Configuration](#configuration)
- [PlaceholderAPI](#placeholderapi)
- [Discord webhooks](#discord-webhooks)
- [Integrations](#integrations)
- [bStats](#bstats)
- [Developer API](#developer-api)
- [FAQ](#faq)
- [Known limitations](#known-limitations)

## What it does

- **Eras with unlock conditions.** A season is a list of eras in one YAML file. The next era starts after a time
  (`after: 3d`), at a date (`at: "2026-12-01 18:00"`), when a boss is killed, when any player first gets an
  advancement, when another plugin or an admin completes an external goal, when a NexusLiveOps campaign succeeds, or
  only by admin command. Conditions can be combined with `any` and `all`.
- **Seven gate types:** `dimension`, `craft`, `equip`, `use`, `enchant-cap`, `potion-cap` and `boss`, plus personal
  conditions (`requires`: an advancement, a minimum playtime or a permission). A blocked player sees in the action bar
  which era lifts the lock and, when its start is known, how long that takes. Locked items are never deleted.
- **Dimension guard.** Every few ticks the plugin checks the world of each online player and sends anyone in a locked
  dimension back to their last allowed spot. This also catches players who got in without an event (Folia, other
  plugins).
- **World border per era.** Borders grow on their own when an era starts. Shrinking or moving a border only happens
  by admin command.
- **Global quotas with serial numbers.** "Only 5 elytra this season" for the whole server. Every copy gets its own
  serial number (stored on the item and shown in the lore). Crafting (also smithing and the crafter), chest loot, item
  frames (the elytra in the End ship), mob drops, block drops and villager trades are counted. When a quota is used
  up, no new copy appears. Copies with the same number are detected, the newer one is marked and admins are told;
  nothing is deleted.
- **Rate profiles per era** for ore drops, chest loot, mob drops and XP, with per-item, per-block, per-loot-table and
  per-mob factors. Quota items never get a rate.
- **Catch-up bonus.** Players who join for the first time in a later era get higher rates for a limited playtime or
  until they reach an advancement.
- **Season end with archive and reset.** `/nseasons end` shows a dry run of every step and asks for confirmation. Worlds
  and player data (inventories, ender chests, advancements, statistics) are moved to the archive or deleted at the
  next server start, before any world is opened, so offline players are reset too. After that, optional adapters
  reset EssentialsX homes and Vault balances, and your own console commands run.
- **Player overview** (`/nseasons`) as a vanilla dialog screen where NexusSeasons can use the server's dialog API (see
  [Player overview and admin dashboard](#player-overview-and-admin-dashboard)), otherwise a chest GUI.
  **Admin dashboard** (`/nseasons admin`) with status, quotas, the latest audit entries and buttons for the next era and
  the season end.
- **Simulation.** `/nseasons simulate` lists what an era change would change (gates, personal conditions, borders,
  quotas, rates, actions, with their placeholders filled in) without changing anything.
- **Era actions** on entering an era: broadcast, title, sound, console command, Discord webhook. Each action runs at
  most once, also when the server crashes during the change.
- **Integrations:** PlaceholderAPI, Discord webhooks, NexusLiveOps, EssentialsX, Vault, and a Java API with four events.
- **Storage:** SQLite (default) or MariaDB/MySQL. Admin actions and state changes go to an audit log table.
- **Three templates included:** `classic-smp`, `hardcore-season` and `speedrun-server`.
- **Languages:** English and German for all texts (MiniMessage).

## Requirements

| | |
|---|---|
| Server | Paper or Folia, 1.21.4 to 26.x. See [Tested platforms](#tested-platforms) for what was tested. |
| Java | What your server version needs: Java 21 for 1.21.x, Java 25 for 26.x. The plugin itself is built for Java 21. |
| Optional | PlaceholderAPI, Vault with an economy plugin, EssentialsX, NexusLiveOps. Without them the rest works. |
| Database | Nothing to install for SQLite. MariaDB or MySQL if you prefer a database server. |

NexusSeasons is a Paper plugin (it ships a `paper-plugin.yml` with a bootstrapper). It does not run on Spigot.

## Tested platforms

All tests ran with test bots (Mineflayer) and the obfuscated jar, on Windows 11, before the 1.0.0 release. The test
suites cover gates, quotas, rates and catch-up, season end and reset, overview, dashboard and simulation, and the
integrations. The "first" and "second release candidate" are the last two builds before the 1.0.0 jar. They differ
from it only in console output (a line about dialogs, readable answers to commands sent over RCON), in comments in the
config files, and in one fix: a season end confirmed over RCON now really runs.

| Platform | What was tested |
|---|---|
| Paper 1.21.4 | All six test suites, the screen tests also with the second release candidate, the gate and reset tests with the first release candidate, the others with pre-release builds; chest GUI (no dialogs on this version); two 2-hour runs with pre-release builds, 20 bots, five eras and a hard kill of the server in each |
| Paper 1.21.6 | All six test suites with the first release candidate; chest GUI (Paper 1.21.6 has no dialog API) |
| Paper 1.21.7 | All six test suites with the first release candidate, the screen tests again with the second release candidate; chest GUI, with an info line at startup that says why (see [Player overview and admin dashboard](#player-overview-and-admin-dashboard)). All passed with the second release candidate |
| Folia 1.21.11 | All six test suites with pre-release builds, the screen tests again with the second release candidate and the gate tests with the first release candidate, including quota races between four bots far apart from each other (different regions); dialogs |
| Paper 1.21.11 | All six test suites; dialogs. The screen tests were repeated with the second release candidate and the gate tests with the first release candidate, the others ran with an earlier build |
| Paper 26.1.2 (Java 25) | All six test suites; dialogs. The quota, rate and screen tests ran with an earlier build |
| Paper 26.3 (Java 25) | Console only: startup, templates, reload, reset planning, reset of single dimensions. No players (the test bots cannot connect to 26.3) |
| Folia 26.3 | Console only, with an earlier build |

In both 2-hour runs (pre-release builds, not the release build) every era change happened exactly once and no quota
went over its limit. Not every check passed: 18 of 19 in the first run and 17 of 19 in the second, where the server
process ended once without a log line while other jobs loaded the test machine. A load test with 20 bots,
with and without a running season, measured a difference in the average tick time of +0.039 ms on Paper 1.21.4 and
+0.035 ms on Folia 1.21.11 (with a build from before the last two fixes; bots are lighter than real players).

The changes in 1.0.1 were tested the same way with the last builds before the 1.0.1 jar: gates, quotas, reset,
screens and integrations on Paper 1.21.4 and Folia 1.21.11, gates and screens on Paper 1.21.11, gates and the season
end with `mode: delete` on Paper 26.1.2. Symbolic links in `reset.keep-in-world` were tested in unit tests on Linux
(WSL), not on a Linux server.

Not tested:

- Paper 1.21.5 and 1.21.8 to 1.21.10, Paper 26.2, other Folia versions.
- Real game clients. All players in the tests were bots.
- Linux servers.
- MariaDB and MySQL on a real database server. The test servers used SQLite; the database code for MariaDB and MySQL
  was only checked in unit tests against H2 in MariaDB mode.
- CMI, and economy plugins other than the one in EssentialsX. EssentialsX on Paper 26.x.
- Players without op rights together with a permissions plugin in the EssentialsX tests (the bots were op).
- ViaVersion with older clients.

PlaceholderAPI was tested with version 2.12.3 together with TAB 6.2.1 (tab list header and footer).

The reset adapters were tested with a real EssentialsX and Vault 1.7.3, using the EssentialsX economy: EssentialsX
2.21.0 on Paper 1.21.4 and EssentialsX 2.22.0 on Paper 1.21.11. Homes and balances of online and offline players were
reset, a server kill right after the homes step was picked up on the next start, and a missing plugin kept the new
season waiting until the step was skipped.

## Installation

1. Stop the server.
2. Put `NexusSeasons-1.0.1.jar` into the `plugins` folder. Optionally install PlaceholderAPI, Vault, EssentialsX or
   NexusLiveOps.
3. Start the server. NexusSeasons creates its folder:

   ```text
   plugins/NexusSeasons/
   ├── config.yml
   ├── messages_en.yml
   ├── messages_de.yml
   ├── gui.yml
   ├── webhooks.yml
   ├── seasons/
   │   ├── classic-smp.yml
   │   ├── hardcore-season.yml
   │   └── speedrun-server.yml
   ├── archive/           (after the first season end)
   └── database.db        (SQLite only)
   ```

   Missing files are created again at the next start. This includes the three bundled templates, also when the
   `seasons` folder already exists (since 1.0.1). Files that are there are never overwritten, so your changes stay. To
   keep a bundled template out for good, rename it with a leading underscore (for example `_speedrun-server.yml`):
   files starting with `_` are not loaded, and the template then counts as present.
4. Choose the language (`language` in `config.yml`) and, if you want, the database. Database settings take effect
   after a full server restart; everything else after `/nseasons reload`.
5. The console shows one line when the plugin is ready, for example
   `NexusSeasons 1.0.1 enabled in ... ms (database: sqlite, Folia: no, language: en, season templates: 3)`.

What happens with errors at startup:

- `config.yml` or the language file has an error, or the database cannot be opened: the plugin logs file, path and
  cause and disables itself.
- A season template has an error: that template is not loaded, the others are. If it is the template of the running
  season, the season pauses until `/nseasons reload` succeeds (see [Concepts](#concepts)).
- `gui.yml` has an error: the bundled layout is used. `webhooks.yml` has an error: webhooks stay off. The plugin keeps
  running in both cases.

NexusSeasons must be in the `plugins` folder when the server starts, and its plugin folder must be inside the server
folder (the default). The world reset runs during the server start; `/reload` and plugin managers like PlugMan do not
run it. Use `/nseasons reload` for configuration changes and a full restart for updates.

## Quick start

Try this on a test server first: the season end resets real worlds. Before the first real `/nseasons end`, back up
the server (see [Season end and reset](#season-end-and-reset)).

Start a season from a template and confirm within 30 seconds:

```text
/nseasons start classic-smp
/nseasons confirm
```

Set the world borders of the first era. A fresh world has the vanilla border (59,999,968 blocks), and NexusSeasons
never shrinks a border by itself:

```text
/nseasons border apply all
/nseasons confirm
```

In `classic-smp` and `hardcore-season` the Nether gets its first border in Era II. Run `border apply all` again when
that era starts, or the Nether keeps the vanilla border.

Look at the season and at what the next era would change:

```text
/nseasons status
/nseasons simulate nether-age
```

Try to enter the Nether. The portal does not take you, and the action bar says when the Nether opens. Open your
overview with `/nseasons`, the dashboard with `/nseasons admin`.

Switch to the next era by hand (the reason goes into the audit log):

```text
/nseasons era next testing
```

End the season. The dry run lists every step; nothing happens before `confirm`:

```text
/nseasons end
/nseasons confirm
```

`classic-smp` resets the three worlds and all player data, so the server counts down (60 seconds by default), kicks
everyone and shuts down. Start it again yourself, or let your host or start script do it. During the start the old
worlds move to `plugins/NexusSeasons/archive/`. Check the result with `/nseasons reset status`.

The next season is now prepared with the same template. Start it with `/nseasons start classic-smp`.

Homes and balances are not reset by `classic-smp`. Its adapters `essentials-homes` and `vault-balance` are in the file
but commented out. Only turn one on when its plugin is installed: without EssentialsX, or without Vault and an
economy plugin, the step fails with "not installed" after the restart, and the new season waits until you run
`/nseasons reset skip adapter:essentials-homes` (or `adapter:vault-balance`) and `/nseasons confirm`.

## Concepts

**Season.** One run from start to reset, numbered `#1`, `#2` and so on. Only one season runs at a time. States:

| State | Meaning |
|---|---|
| `PREPARING` | Prepared after a season end, waiting for `/nseasons start`. Nothing is locked or limited yet. |
| `ACTIVE` | Running. |
| `FINALE` | Running in the last era. |
| `ARCHIVED` | Ended and archived. |

A season can also be **paused**: when its template is missing or has an error after a restart, no gates, quotas or
rates apply and no era changes until the file is fixed and `/nseasons reload` succeeds. Players see the reason in the
overview.

**Template.** A YAML file in `plugins/NexusSeasons/seasons/`. The file name is the template id
(`classic-smp.yml` is `classic-smp`). A season is started from a template.

**Era.** A stage of the season, with its own gates, quotas, rates, world border and actions. Eras run in the order of
the file. An admin can jump to any era with `/nseasons era set`, also backwards.

**Gate.** Blocks an action until a later era: entering a dimension, crafting, wearing or using an item, enchantments
or potion effects above a level, summoning a boss. Gates are set per era and are not carried into the next one. A gate
can also have personal conditions (`requires`) that a player must meet even when the era allows the action. Players
with `nexusseasons.bypass.<gate>` or `nexusseasons.bypass.*` ignore gates.

**Quota.** A server-wide limit for one item per season, for example 5 elytra. The plugin counts how often a copy
comes into existence, not who owns it. A quota applies from the first era that lists it until the season ends. With
`release-on-destroy: true` a provably destroyed copy (lava, fire, void, cactus, explosion, despawn) frees its slot;
the default is `false`. Copies without a number (made before the installation, or created by a command) get a number
the first time a player touches them and count against the quota; if the quota is already full, admins are told and
the item stays.

**Rate profile.** Factors for ore drops, chest loot, mob drops and XP per era, from 0 to 10. Like gates, rates are not
carried over: an era without `rates` drops everything as in vanilla. Only vanilla drops change.

**Catch-up bonus.** Optional, per template. Players seen for the first time in the `from-era` or later get extra rates.
Playtime only counts while they are online. The bonus ends after its playtime, when the player gets an advancement,
or by admin command, and never starts again by itself.

**Archive and reset.** `/nseasons end` archives the season and plans the reset. Worlds and player data are handled at
the next server start, in the Paper bootstrap of the plugin, before the server opens any world. Adapters and commands
run once all plugins are enabled. Until every step is done or skipped, the next season stays `PREPARING`. See
[Season end and reset](#season-end-and-reset).

## Commands

The main command is `/nseasons`, with the alias `/seasons`. Without arguments it opens the overview for players and
shows the help in the console. `/nseasons help` (or `/nseasons ?`) lists the commands you may use.

| Command | Permission | What it does |
|---|---|---|
| `/nseasons` | `nexusseasons.use` | Opens the player overview (console: the help). |
| `/nseasons help` | `nexusseasons.use` | Lists the commands you may use. Alias `?`. |
| `/nseasons overview` | `nexusseasons.use` | Players only. Opens the player overview. |
| `/nseasons admin` | `nexusseasons.admin` | Players only. Opens the admin dashboard. Alias `dashboard`. |
| `/nseasons status` | `nexusseasons.use` | Season, state, current era, next era with its condition and countdown, rates, your catch-up bonus, reset state. |
| `/nseasons start <template>` | `nexusseasons.admin` | Starts a season from a template. Asks for confirmation. After a season end only the prepared template can start. |
| `/nseasons era next [reason]` | `nexusseasons.era` | Switches to the next era right away. Since 1.0.1 it waits during a running era change and runs right after it (at most one waits). |
| `/nseasons era set <era> [reason]` | `nexusseasons.era` | Switches to any era, also backwards. Asks for confirmation. |
| `/nseasons border status` | `nexusseasons.border` | World border of each world now and the size the era wants. |
| `/nseasons border apply <world\|all> [reason]` | `nexusseasons.border` | Sets the border to the era size, also when it shrinks or moves. Asks for confirmation. |
| `/nseasons quota` | `nexusseasons.quota` | All quotas in force with used and free slots. |
| `/nseasons quota <id> [info]` | `nexusseasons.quota` | Counter of one quota and its first 10 serial numbers with state and first holder. |
| `/nseasons quota <id> add <amount> [reason]` | `nexusseasons.quota` | Changes the maximum by an amount (negative lowers it). Asks for confirmation. |
| `/nseasons quota <id> release <serial> [reason]` | `nexusseasons.quota` | Frees the slot of one copy. The serial can be complete (`3-elytra-5`) or just the number (`5`). Asks for confirmation. |
| `/nseasons serial [serial]` | `nexusseasons.serial` | Origin and history of a serial number. Without an argument: the item in your main hand. |
| `/nseasons rates [era]` | `nexusseasons.rates` | Rate profile of the current or a named era of the running season and the catch-up settings of its template. |
| `/nseasons catchup <player> [info]` | `nexusseasons.catchup` | Catch-up bonus of a player, also offline. |
| `/nseasons catchup <player> end [reason]` | `nexusseasons.catchup` | Ends a running bonus. |
| `/nseasons catchup <player> grant [duration] [reason]` | `nexusseasons.catchup` | Starts the bonus again with played time 0 and the template's limit or the given one (1m to 30d). |
| `/nseasons end [template\|-] [reason]` | `nexusseasons.reset` | Ends the running season: dry run first, then confirmation. The first argument is the template of the next season (`-` or nothing: the same one). |
| `/nseasons reset [status]` | `nexusseasons.reset` | Every reset step with state, attempts and message, and what to do next. |
| `/nseasons reset retry <step>` | `nexusseasons.reset` | Retries a failed or uncertain step (adapters and commands at once, world steps at the next start). |
| `/nseasons reset skip <step> [reason]` | `nexusseasons.reset` | Skips a step. Asks for confirmation. |
| `/nseasons reset cancel [reason]` | `nexusseasons.reset` | Cancels the reset while no step has started. Asks for confirmation. |
| `/nseasons archive [list]` | `nexusseasons.archive` | Lists archived seasons. |
| `/nseasons archive <season>` | `nexusseasons.archive` | Summary of an archived season (`3` or `#3`): duration, eras, quota holders, hall of fame, archive folder. |
| `/nseasons simulate <era>` | `nexusseasons.simulate` | What switching from the current era to `<era>` would change. Needs a running season. |
| `/nseasons simulate <template> <from> <to>` | `nexusseasons.simulate` | Compares two eras of any template, also without a season. |
| `/nseasons condition complete <id> [reason]` | `nexusseasons.condition` | Completes `external: <id>`, or with `liveops:<campaign>` every `liveops-goal` of that campaign in the current era. |
| `/nseasons condition list` | `nexusseasons.condition` | All `external` and `liveops-goal` conditions of the running template with their state. |
| `/nseasons webhook test` | `nexusseasons.admin` | Sends the test message from `webhooks.yml` and shows Discord's answer. Works while `enabled: false`. |
| `/nseasons confirm` | `nexusseasons.use` | Confirms your last `start`, `end`, `era set`, `border apply`, `quota add`, `quota release`, `reset skip`, `reset cancel` or the next-era button of the dashboard. |
| `/nseasons reload` | `nexusseasons.admin` | Checks and reloads `config.yml`, the language file, `gui.yml`, `webhooks.yml` and all templates. |

Notes:

- **Confirmations** are valid for 30 seconds and belong to the sender who asked. A new request replaces the old one.
  The permission of the original command is checked again on `confirm`. If the season or era changed in between,
  nothing happens and you are told to run the command again.
- **Reasons** go into the audit log.
- **Step ids** for `reset` look like `world:world`, `player-data:playerdata`, `adapter:vault-balance` or `command:0`.
  `/nseasons reset status` and the dry run of `end` show them.
- **RCON:** commands that finish later (`confirm`, `era next`, `reload`, `serial`, `condition complete`,
  `webhook test` and others) answer RCON with a short note and write the result to the server console.
  `simulate` answers directly.

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `nexusseasons.*` | `op` | `nexusseasons.admin` and `nexusseasons.use`. Sets `nexusseasons.bypass.*` to `false`. |
| `nexusseasons.use` | `true` | `/nseasons`, the overview, `help`, `status`, `confirm` |
| `nexusseasons.admin` | `op` | Dashboard, `start`, `reload`, `webhook test`, notices when a world border should shrink or move. Includes every permission below except the bypasses. |
| `nexusseasons.era` | `op` | `era next`, `era set` and the next-era button of the dashboard |
| `nexusseasons.border` | `op` | `border status`, `border apply` |
| `nexusseasons.quota` | `op` | `quota` |
| `nexusseasons.serial` | `op` | `serial` |
| `nexusseasons.rates` | `op` | `rates` |
| `nexusseasons.catchup` | `op` | `catchup` |
| `nexusseasons.reset` | `op` | `end`, `reset` and the end button of the dashboard |
| `nexusseasons.archive` | `op` | `archive` |
| `nexusseasons.simulate` | `op` | `simulate` |
| `nexusseasons.condition` | `op` | `condition complete`, `condition list` |
| `nexusseasons.notify` | `op` | Notices about duplicate serial numbers, quota overflows, missing copies and the state of a reset |
| `nexusseasons.bypass.*` | `false` | Ignore every gate. Not granted to ops and not part of `nexusseasons.*` or `nexusseasons.admin`. |
| `nexusseasons.bypass.<gate>` | `false` | Ignore one gate type: `dimension`, `craft`, `equip`, `use`, `enchant-cap`, `potion-cap`, `boss`. Registered when the plugin starts, as children of `nexusseasons.bypass.*`. |

Operators are blocked by gates like everyone else, so testing an era as op shows what players see. Give the bypass
explicitly, for example to builders. `nexusseasons.*` sets `nexusseasons.bypass.*` to `false` on purpose, so that
LuckPerms does not grant the bypasses through its `nexusseasons.*` wildcard. A root `*` in a permission plugin is a
different case: give staff `nexusseasons.*` rather than `*` if they should stay gated.

Personal conditions can ask for any permission you like (`requires` with `permission: "group.veteran"`).

## Season templates

One file per template in `plugins/NexusSeasons/seasons/`. File and era ids use `a-z`, `0-9`, `_` and `-` (at most 64
characters). Files whose name starts with `_` are skipped, so drafts can stay in the folder. All texts use
[MiniMessage](https://docs.advntr.dev/minimessage/format).

**Each bundled template starts with a comment block that explains every key.** Copy one and change it. This section is
an overview.

```yaml
name: "<gold>Classic SMP"

eras:
  stone-age:
    display: "<gray>Era I – Stone Age"
    world-border: { world: 3000 }
    gates:
      dimension: [NETHER, THE_END]
      equip: [DIAMOND_HELMET, DIAMOND_CHESTPLATE, DIAMOND_LEGGINGS, DIAMOND_BOOTS]
      enchant-cap: { PROTECTION: 2, SHARPNESS: 3, MENDING: 0 }
    rates: { ore: 0.75, chest-loot: 0.75 }
    unlock-next:
      any:
        - after: 3d
        - command: true

  end-age:
    display: "<light_purple>Era III – End"
    quotas:
      elytra: { item: ELYTRA, max: 5, release-on-destroy: true }
      dragon-egg: { item: DRAGON_EGG, max: 1 }
    gates:
      requires:
        THE_END: { advancement: "minecraft:nether/obtain_blaze_rod" }
    on-enter:
      - "broadcast: <light_purple>The End is open!"

catch-up:
  enabled: true
  from-era: end-age
  rates: { ore: 1.5, xp: 1.5 }
  duration: 6h
  ends-when-advancement: "minecraft:nether/obtain_blaze_rod"

reset:
  worlds: [world, world_nether, world_the_end]
  mode: archive
  player-data: true
  # Off in the bundled file; only turn them on when EssentialsX or Vault is installed.
  # adapters:
  #   essentials-homes: true
  #   vault-balance: { set-to: 0 }
  commands: []
```

### Unlock conditions (`unlock-next`)

| Condition | Met when |
|---|---|
| `after: 3d` | this long after the era started, real time (`s`, `m`, `h`, `d`, `w`) |
| `at: "2026-12-01 18:00"` | at this date and time, in `time-zone` from `config.yml`, or with an offset (`"2026-12-01T18:00+01:00"`) |
| `command: true` | never by itself; an admin uses `/nseasons era next` |
| `boss-killed: WITHER` | a boss was killed (`WITHER`, `ENDER_DRAGON`, `ELDER_GUARDIAN`, `WARDEN`); long form with `count` and `since: season\|era` |
| `first-advancement: "minecraft:end/kill_dragon"` | any player has the advancement; long form with `since: era` |
| `external: <id>` | `/nseasons condition complete <id>` or a plugin through the API completed it; counts for the rest of the season |
| `liveops-goal: <campaign>` | a NexusLiveOps run of the campaign ends with `SUCCESS` during this era; also `milestone: <stage>` or `outcome: any` |
| `any: [...]` / `all: [...]` | at least one / every listed condition; can be nested |

An era without `unlock-next` only moves on with `/nseasons era next`. Time-based conditions show a boss bar countdown
once the next era is less than `bossbar.show-within` away (default 24 hours).

### Gates

| Gate | Example | Blocks |
|---|---|---|
| `dimension` | `[NETHER, THE_END]` | entering the dimension: portals, ender pearls, vehicles and mounts, items and mobs in portals, `/tp` (see `gates.command-teleports`). The overworld cannot be locked. |
| `craft` | `[NETHERITE_*]` | crafting table, smithing table, crafter |
| `equip` | `[ELYTRA, DIAMOND_HELMET]` | wearing armor, elytra, carved pumpkins, heads. Pieces worn when an era starts or on join go to the inventory, the ender chest or the ground at the player (they do not despawn). |
| `use` | `[TOTEM_OF_UNDYING]` | using the item: right click, eating, drinking, gliding, totems |
| `enchant-cap` | `{ PROTECTION: 2, MENDING: 0 }` | enchantments above the level: enchanting table, anvil, villager trades, loot, fishing. `0` forbids it. |
| `potion-cap` | `{ STRENGTH: 1 }` | effects above the level (Strength II is level 2). `0` forbids it. |
| `boss` | `[WITHER]` | summoning `WITHER` or `ENDER_DRAGON` |

Items use Minecraft names, case does not matter, `minecraft:` is optional, and `*` matches any text. Quote patterns
that start with `*`. A pattern that matches nothing is an error.

### Quotas, rates, borders, actions

- **Quotas:** `<id>: { item: ELYTRA, max: 5, release-on-destroy: false }`. The id is part of every serial number
  (`<season>-<id>-<number>`, for example `3-elytra-2`). `max` is 1 to 100,000. A later era may list the same id again
  to change `max` or `release-on-destroy`, but not the item.
- **Rates:** short form `rates: { ore: 0.75, chest-loot: 0.75, mob-drops: 1.0, xp: 0.75 }`, or a long form per area
  with `default`, `items`, the source (`blocks`, `tables`, `entities`, `sources`) and `remove`. Factors can be written
  as `0.75`, `1.5x` or `50%`. Whole factors are exact; others decide per item at random and match the factor on
  average. Fortune and Looting are part of the vanilla drop, the factor applies on top.
- **World border:** `world-border: { world: 3000, nether: 1000 }` (diameter in blocks), or the long form
  `{ size: 6000, center: [0, 0], grow: 10m }`. An era without an entry for a world keeps the border of the era before.
- **Actions (`on-enter`):** `broadcast: <text>`, `title: <title>|<subtitle>`, `sound: <key> [volume] [pitch]`,
  `console: <command>`, `discord-webhook: <template>`. Each action runs at most once per era; give actions a fixed
  `id:` if you reorder the list of a running era.

### The bundled templates

| Template | Idea |
|---|---|
| `classic-smp` | Overworld first, the Nether after three days, the End after a week or a community goal, then a finale an admin starts. Elytra quota 5, dragon egg 1, catch-up bonus from the Nether era. Worlds and player data go to the archive; the adapters for homes and balances are commented out. |
| `hardcore-season` | Small world, low rates, no totems at first. The End only after a week and a killed Wither. Trident and elytra quotas. |
| `speedrun-server` | The whole server races through the game in a few hours. The Nether and the End open when the first player reaches a story advancement or on a timer; the season is won when the dragon dies. Higher rates until the End. Worlds are deleted at the end. |

Eras, gates, quotas, rates and reset of each template in detail: [templates.md](templates.md).

After `/nseasons start <template>`, run `/nseasons border apply all` once (see [Quick start](#quick-start)).

### Editing a template

`/nseasons reload` checks every file before anything changes. If one file has an error, the whole reload is refused,
the previous configuration stays active, and the console lists file, path and cause of every problem. A reload can
change the template of the running season; only the item of a quota that already runs must stay the same. If it
changes anyway, that quota hands out nothing until the template matches the database again (the console says so).

## Season end and reset

> **Back up your server before the first `/nseasons end`:** the worlds, the `plugins` folder and the data of your
> economy and Essentials plugins. `mode: delete` and the adapters `essentials-homes` and `vault-balance` cannot be
> undone. The archive keeps the season results and, with `mode: archive`, the old worlds and player data, but no
> homes and no balances. NexusSeasons is not a backup tool.

`/nseasons end` runs in this order:

1. **Dry run.** You see the next season and template, the archive folder, every step with id, kind and target,
   warnings (for example when `level-seed` is set and the new world would get the same seed) and the number of known
   players.
2. **Confirm.** The season is archived, the next one is prepared as `PREPARING`, and `reset-pending.json` is written
   to the plugin folder.
3. **Shutdown** (only when worlds or player data are reset). A countdown runs (`reset.shutdown-countdown`, default
   60 s), all players are kicked and the server stops. NexusSeasons does not restart the server; start it yourself or
   let your host or start script do it.
4. **World steps at the next start.** NexusSeasons is a Paper plugin with a bootstrapper. Paper and Folia call it
   before they open any world, the main world included. There the world folders and player data are moved to
   `plugins/NexusSeasons/archive/<season>-<template>/` (`mode: archive`, the default) or deleted (`mode: delete`).
   Each step is written back to the file, so a crash in the middle continues at the next start instead of repeating.
   What `reset.keep-in-world` lists (default: `datapacks` and `paper-world.yml`) is copied into the new, otherwise
   empty world folder. On Linux and macOS a symbolic link in an entry, or the entry itself as a link (for example
   `datapacks` pointing to a shared datapack folder), is copied as a link: NexusSeasons never follows it, so its target
   is not touched and the new world points to the same place. Junctions and Windows links are refused before anything
   changes, and an entry may not lie behind a link (`datapacks/x` when `datapacks` is a link: list `datapacks`).
5. **Adapters and commands** run once all plugins are enabled: `essentials-homes`, `vault-balance`, then your
   `commands`. Each command runs at most once.
6. **Done.** The next season can start. If a step fails, it waits for `/nseasons reset retry <step>` or
   `skip <step>`, and the season stays `PREPARING` until every step is done or skipped.

Without `worlds` and `player-data` there is no restart: the adapters and commands run right after the confirmation.
Without a `reset` block the season is only archived.

**Good to know:**

- `player-data: true` resets inventories, ender chests, advancements and statistics of all players, offline ones too.
  When the main world is in `worlds`, its player data goes with it either way.
- The new main world gets the seed from `level-seed` in `server.properties`. Leave it empty for a new random seed.
- **Nether or End without the main world.** If only `world_nether` and/or `world_the_end` are reset, they come back
  with the same seed and the same terrain as before: on Paper 26.x with the seed of the main world, up to Paper 1.21.x
  with `level-seed` (empty there means a new random seed). The dry run warns about it. Reset the main world too for new
  terrain.
- `end` only plans when `level-name` in `server.properties` is the world the server runs (not with a different
  `--world` start option). A world whose id differs from the one at planning time (for example a plan restored from a
  backup of the plugin folder) is not touched.
- **Paper 26.x** keeps the Nether, the End and the player data inside the main world folder
  (`world/dimensions/minecraft/...`, `world/players/...`). There `world_nether` and `world_the_end` in `worlds` mean
  these folders, and they go with the main world when it is listed too. The server creates the new Nether and End
  folders itself, so their `paper-world.yml` starts with the defaults.
- **Statistics for the archive** (`archive.stats` in `config.yml`, with a hall of fame) are only collected when the
  season ends with a world or player-data reset. The archive always holds eras, quota holders and serial numbers.
  `/nseasons archive` shows it in game.
- Quotas, serial numbers, catch-up progress and the audit log of old seasons stay in the database.

## Player overview and admin dashboard

`/nseasons` opens the overview: the current era and the time left, what the next era unlocks, the quotas with their
state (`Elytra 3/5`) and the personal conditions the player still lacks. `/nseasons admin` opens the dashboard with
the status, the next change, the quotas, the latest audit entries, and buttons for the next era and the season end.
The buttons work like the commands: they check the permission again and ask for confirmation.

How the screens look is set by `gui.mode` in `config.yml`:

- `auto` (default): the vanilla dialog screen when the server has a Paper dialog API that NexusSeasons can use,
  otherwise a chest GUI. Paper 1.21.6 has no dialog API. Paper 1.21.7 has one, but it lacks a method NexusSeasons
  needs to close dialogs, so 1.21.7 also gets the chest GUI and the console says why in an info line ("dialog API
  incomplete"). With ViaVersion,
  players on clients older than 1.21.6 get the chest GUI.
- `dialog`: like `auto`, but warns at startup when dialogs are not available.
- `chest`: always the chest GUI.

The console says once at startup which one is used. Dialogs were tested on Paper 1.21.11, Paper 26.1.2 and Folia
1.21.11; on Paper 1.21.4, 1.21.6 and 1.21.7 the chest GUI is used. Rows, slots and materials of the chest GUI are in
`gui.yml`, all texts in the language files. Players can never take items out of the chest GUI.

## Configuration

All files are commented; the comments explain every key, its default and its allowed range. A reload with errors
keeps the previous configuration and names file, path and cause.

| File | Contents |
|---|---|
| `config.yml` | Language, time zone, database, audit log, boss bar, gate settings, quota settings, rates and catch-up, reset and archive settings, `gui.mode`, debug |
| `messages_en.yml`, `messages_de.yml` | All texts (MiniMessage). Keys you delete fall back to the bundled defaults. |
| `gui.yml` | Layout of the chest GUI: rows, title, slots, materials |
| `webhooks.yml` | Discord webhook URL, delivery settings and one message per event |
| `seasons/*.yml` | Season templates, see [Season templates](#season-templates) |

Settings in `config.yml` you are most likely to change:

| Key | Default | Meaning |
|---|---|---|
| `language` | `en` | `en` or `de` |
| `time-zone` | `system` | Time zone for `at:` conditions without an offset, for example `Europe/Berlin` |
| `database.type` | `sqlite` | `sqlite` or `mariadb` (also for MySQL). Restart needed. |
| `database.table-prefix` | `nseasons_` | Prefix of every table name |
| `bossbar.show-within` | `24h` | Show the countdown bar when the next era is closer than this |
| `gates.message-cooldown` | `3s` | Minimum time between two action bar messages for the same gate and player |
| `gates.guard-interval` | `10` | Ticks between two checks of the dimension guard |
| `gates.command-teleports` | `false` | `true` lets teleports by commands and plugins into a locked dimension through (Paper only) |
| `gates.border-grow` | `5m` | How long a border takes to grow when an era starts |
| `gates.border-shrink` | `1m` | How long `border apply` takes to shrink a border |
| `quotas.show-holders` | `false` | Name the first holders when a quota is used up |
| `quotas.scan-interval` | `5m` | Background check of online players for duplicates; `0s` turns it off |
| `quotas.scan-containers` | `true` | Check containers when a player opens them |
| `quotas.lore` | `true` | Show the serial number as a lore line |
| `rates.enabled` | `true` | `false` turns off all rates and catch-up bonuses (for testing) |
| `reset.shutdown-countdown` | `60s` | Countdown before the shutdown for a reset |
| `reset.keep-in-world` | `[datapacks, paper-world.yml]` | What a reset world keeps |
| `archive.stats` | play time, deaths, mob and player kills, ores | Statistics stored per player in the archive |
| `archive.hall-of-fame` | `10` | Best players per statistic; `0` turns it off |
| `gui.mode` | `auto` | `auto`, `dialog` or `chest` |

## PlaceholderAPI

With PlaceholderAPI installed, NexusSeasons registers the expansion `nexusseasons` itself; nothing has to be
downloaded with `/papi ecloud`. It is registered again if PlaceholderAPI starts after NexusSeasons. Placeholders can
be requested from any thread, so TAB and scoreboard plugins can use them asynchronously, also on Folia. Values are
plain text; only the `_display` placeholders keep the colors from the template.

| Group | Placeholders |
|---|---|
| Season and era | `era`, `era_name`, `era_display`, `era_number`, `era_count`, `next_era`, `next_era_name`, `next_era_display`, `time_left`, `time_left_seconds`, `unlocks_next`, `season`, `season_display`, `season_id`, `season_template`, `state`, `state_display`, `paused` |
| Quotas | `quota_<id>_used`, `quota_<id>_max`, `quota_<id>_remaining` |
| Rates | `rate_<area>`, `rate_<area>_raw` (`ore`, `chest-loot`, `mob-drops`, `xp`) |
| Gates | `locked_<type>_<entry>`, for example `locked_dimension_the_end` |
| Catch-up | `catchup_active`, `catchup_time_left` |

Write them as `%nexusseasons_era%`. Examples, empty values and the exact rules are in
[placeholders.md](placeholders.md).

## Discord webhooks

`webhooks.yml` posts to one Discord channel. It is off by default (`enabled: false`).

1. In Discord: Channel settings, Integrations, Webhooks, New Webhook, Copy Webhook URL.
2. Put the URL into `url`, or into the environment variable `NEXUSSEASONS_WEBHOOK_URL` so it does not sit in the
   file. The variable needs a server restart; a changed `url` works after `/nseasons reload`.
3. Run `/nseasons webhook test`, then set `enabled: true` and reload.

| Event | Default | When |
|---|---|---|
| `era-change` | on | an era changes (not at the season start) |
| `season-start` | on | a season starts |
| `season-end` | on | `/nseasons end` was confirmed; `{reason}` is the reason given to `end` (empty without one; since 1.0.1, an existing `webhooks.yml` keeps its text, so add `{reason}` there yourself) |
| `reset-done` | on | every reset step is done or skipped |
| `reset-failed` | on | a reset step waits for `retry` or `skip` |
| `quota-exhausted` | on | the last copy of a quota was handed out |
| `quota-issued` | off | a copy got its serial number |
| `duplicate-detected` | off | two copies with the same serial number were found |

Each event has its own text or embed with `{placeholders}`. The on-enter action `discord-webhook: <id>` sends a
message from `templates` in `webhooks.yml`. Messages are sent one after another on their own thread; the server never
waits for Discord. Rate limits (HTTP 429) are waited out, server errors are retried. Nobody is pinged unless you allow
it in `allowed-mentions`. The URL never appears in the log, only its host.

## Integrations

All integrations are optional. NexusSeasons declares them in its `paper-plugin.yml` and loads after them.

- **PlaceholderAPI:** see [PlaceholderAPI](#placeholderapi). Without it the console says once that the placeholders
  are off.
- **Vault:** the reset adapter `vault-balance: { set-to: 0 }` sets the balance of every known player to the start value.
  Vault has no "set balance" call, so the adapter withdraws or deposits the difference. It needs Vault and an economy
  plugin. Tested with Vault 1.7.3 and the EssentialsX economy (EssentialsX 2.21.0 on Paper 1.21.4, 2.22.0 on Paper
  1.21.11); other economy plugins and CMI were not tested. With `set-to: 0`, a player who has no account yet does not
  get one.
- **EssentialsX:** the reset adapter `essentials-homes: true` deletes every home of every known player through the
  EssentialsX API, offline players included. Tested with EssentialsX 2.21.0 on Paper 1.21.4 and 2.22.0 on Paper
  1.21.11. EssentialsX does not support Folia.
- **Reset commands:** for everything else (ranks, claims, jobs), list console commands under `reset.commands`.
- **NexusLiveOps:** the unlock condition `liveops-goal: <campaign>` waits for a community goal. Only runs that end, or
  stages that are reached, after the era began count, and also runs that happened while NexusSeasons was not
  connected are picked up. Without NexusLiveOps the template still loads, the console warns once per condition, and an
  admin completes the goal with `/nseasons condition complete liveops:<campaign>`. Tested with NexusLiveOps 1.0.0 on
  Paper 1.21.4 and Folia 1.21.11.
- **TAB:** works with the placeholders. On Paper 1.21.4, TAB 6.2.1 did not load in our tests because Paper's plugin
  remapper cannot read its Java 25 classes ("Unsupported class file major version 69"). Starting the server with
  `-Dpaper.disablePluginRemapping=true` fixed it. This is a problem between TAB and Paper 1.21.4, not NexusSeasons.
  The flag turns off Paper's remapping for every plugin, so check that your other plugins still load. Paper 1.21.6,
  Paper 1.21.7 and Folia 1.21.11 loaded TAB without the flag.
- **ViaVersion:** decides per player between dialog and chest GUI (see above). Only tested on Paper 26.3 next to
  NexusSeasons, not with older clients.

## bStats

NexusSeasons sends anonymous usage statistics to [bStats](https://bstats.org/plugin/bukkit/NexusSeasons/35837) (plugin
id 35837): the standard bStats data such as server count, player count, server software, Minecraft and Java version,
plus seven NexusSeasons charts:

- `template`: which bundled template runs. Your own templates only show up as `custom`.
- `season_state`: none, preparing, active, finale or paused.
- `database_type`: `sqlite` or `mariadb`.
- `screens`: dialog or chest GUI.
- `integrations`: which of PlaceholderAPI, Vault, Essentials and NexusLiveOps are active.
- `webhook`: whether the Discord webhook is on.
- `reset_mode`: `archive`, `delete` or none, from the template of the current season.

Player names, season names and texts from your templates are never sent. To opt out, set `enabled: false` in
`plugins/bStats/config.yml`; this turns bStats off for all plugins on the server. Apart from bStats, your own Discord
webhook and your own MariaDB or MySQL server, NexusSeasons makes no internet connections.

## Developer API

NexusSeasons has a small Java API in `de.nexus.seasons.api`:

- read the season (`currentSeason()`), the era (`currentEra()`) and whether the season is paused;
- check gates for everybody or for one player (`isLocked`, `levelCap`);
- read quotas (`quota(id)`, `quotas()`);
- complete an `external: <id>` condition (`completeExternal`);
- listen to `SeasonEraChangeEvent`, `SeasonGateBlockEvent` (cancellable: lets the player through once),
  `SeasonQuotaIssueEvent` and `SeasonResetEvent`.

The API classes keep their names in the obfuscated jar. You compile against `nexusseasons-api-<version>.jar` and do not
shade it. The jar, its sources and its javadoc are on the
[releases page](https://github.com/TDSTOS/NexusSeasons-API/releases) of this repository. Because NexusSeasons is a
Paper plugin, a Bukkit plugin declares `softdepend: [NexusSeasons]`, and a Paper plugin needs `join-classpath: true` in
its dependency entry. Setup, thread rules, examples and what happens in edge cases: [README](../README.md).

## FAQ

**I am op and still cannot enter the Nether. Why?**
Gates apply to operators too. Only `nexusseasons.bypass.dimension` or `nexusseasons.bypass.*` let a player through,
and nobody has them by default.

**The era allows it, but a player is still blocked.**
Check the personal conditions (`requires`) of the era: an advancement, playtime or permission. The player sees what
is missing in `/nseasons`, and the action bar names it.

**The world border did not change when the season started.**
Borders only grow by themselves. A fresh world has the vanilla border, which is larger than any era border, so run
`/nseasons border apply all` once after `start`. The same goes for any era whose border is smaller than the current
one.

**No countdown bar appears.**
The bar only appears when the next era starts at a known time (`after:` or `at:`) and is less than
`bossbar.show-within` away. Conditions like `command`, `boss-killed` or `external` have no known time.

**How do I test a season without waiting days?**
Use `/nseasons simulate`, `/nseasons era next` and `/nseasons era set`, or copy a template and use short times such as
`after: 10m`.

**A quota item says "can't be handed out right now".**
The counters are still loading after a start or season change, the database has a problem, or the quota is locked
because its item in the template no longer matches the database. The console says which.

**Can players craft several quota items with shift-click?**
No. Quota items come one at a time; the player takes each copy with an empty cursor or into a free slot.

**What happens to quota items made with `/give`?**
Copies without a serial number get one the first time a player touches them and count against the quota. If the
quota is full, admins with `nexusseasons.notify` are told and the item stays.

**The server did not come back after `/nseasons end`.**
NexusSeasons only shuts the server down. Start it again, or set up your host or start script to restart it.

**A reset step shows FAILED.**
Read the message in `/nseasons reset status`. Fix the cause and use `/nseasons reset retry <step>`, or
`/nseasons reset skip <step>` if you do not need it. Adapter steps fail with "not installed" when EssentialsX or Vault
is missing. `vault-balance` shows the same message when Vault is installed but no economy plugin is registered.

**Do rates change drops from other plugins?**
No. Rates only change vanilla drops. Other plugins can read `%nexusseasons_rate_ore%` and similar placeholders.

**Can several servers share one season?**
Not in 1.0. Each server has its own season and quotas.

## Known limitations

- **One season per server.** No shared season or quotas across a network.
- **Vanilla items only.** Gates and quotas use Minecraft materials. Custom items from ItemsAdder, Nexo, MMOItems and
  similar plugins are not supported in 1.0.
- **Folia and command teleports.** `gates.command-teleports` only works on Paper. Folia fires no teleport event when a
  player changes worlds, so there only the bypass permission lets a player stay in a locked dimension.
- **Instant potion effects.** Instant Health and Instant Damage above a `potion-cap` are lowered to the allowed
  level. Other instant effects above a cap (Saturation, effects from other plugins) still keep the whole potion from
  working on that player.
- **Rates.** Explosions, pistons and water fire no drop event, so blocks broken that way drop as in vanilla. If an
  auto-pickup or telekinesis plugin takes the ore drops, a player gets at most one stack of the boosted amount (the
  console says so once). XP gets its rate when it is picked up; XP from a player's death (at most 100 points) can merge
  into an orb of the same value and then get the rate too.
- **Era actions after a crash.** An action that was running when the server crashed is not repeated. The console
  warns and the audit log records it as uncertain.
- **Events after a crash.** API events are called at most once. An event that was not called before a crash is lost.
- **Reset needs a real server start.** World steps only run in the bootstrap at server start. The plugin folder must
  be inside the server folder; otherwise `end` and `reset` are disabled and the console says why.
- **Reset tests.** The world reset was tested on Windows only. The adapters were tested with EssentialsX and its
  economy through Vault, not with CMI or other economy plugins. The dry run of `/nseasons end` does not warn when the
  plugin of a turned-on adapter is missing; the step fails after the restart and waits for `reset skip`. The Discord
  posts `reset-done` and `reset-failed` and the API events `SeasonResetEvent` `DONE` and `FAILED` were not checked on
  a server.
- **Dialogs.** The dialog screens need the Paper dialog API. Paper 1.21.6 and 1.21.7 use the chest GUI (see
  [Player overview and admin dashboard](#player-overview-and-admin-dashboard)). Dialogs were tested on Paper 1.21.11,
  26.1.2 and Folia 1.21.11; Paper 1.21.8 to 1.21.10 were not tested.
- **Placeholders in scoreboards.** Tested in the tab list of TAB (header and footer), not in a sidebar.
- **Database.** MariaDB and MySQL were not tested on a real database server, only in unit tests against H2 in
  MariaDB mode. All test servers used SQLite.
- **No plugin reload at runtime.** `/reload`, PlugMan and similar tools are not supported. Use `/nseasons reload` and a
  full restart for updates.
