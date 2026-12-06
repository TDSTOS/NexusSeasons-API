# NexusSeasons API

NexusSeasons is a season plugin for Paper and Folia survival servers. A season is split into eras, and each era
decides which dimensions are open, which items can be crafted, worn or used, how high enchantments and potions go, how
many copies of a rare item may exist on the whole server, and how much ores, chests and mobs drop. The next era starts
after a set time, at a date, when a boss dies, when the community reaches a goal or when an admin says so. At the end
of the season NexusSeasons archives the results and resets worlds and player data, offline players included.

- Plugin: [NexusSeasons on BuiltByBit](https://builtbybit.com/resources/nexusseasons-smp-progression-resets.143673/)
- Javadoc online: [tdstos.github.io/NexusSeasons-API](https://tdstos.github.io/NexusSeasons-API/)
- Questions or problems: [Discord](https://discord.gg/6bY6Vw78Ke)

This repository holds the documentation and the Java API. The plugin itself is not in here; the API jars are attached
to the [releases](https://github.com/TDSTOS/NexusSeasons-API/releases).

## Documentation for server owners

- [Server guide](docs/server-guide.md): requirements, tested platforms, installation, quick start, commands,
  permissions, season templates, season end and reset, screens, configuration, webhooks, integrations, bStats, FAQ and
  known limitations.
- [Season templates](docs/templates.md): the three bundled templates `classic-smp`, `hardcore-season` and
  `speedrun-server`, era by era.
- [Placeholders](docs/placeholders.md): every PlaceholderAPI placeholder with examples and empty values.
- [Changelog](CHANGELOG.md): what changed in each version and how to update.

## Developer API

A small Java API for plugins that want to work with NexusSeasons: read the running season and era, check gates and
global quotas, complete an `external: <id>` unlock condition, and listen to four Bukkit events (era changed, a gate is
about to stop a player, a quota copy got its serial number, season end and reset).

- API version: **1** (NexusSeasons 1.0.0 and 1.0.1), see [Versioning](#versioning)
- Java 21; Paper and Folia 1.21.4 to 26.x (what was tested is listed in the
  [server guide](docs/server-guide.md#tested-platforms))
- Packages: `de.nexus.seasons.api` and `de.nexus.seasons.api.event`
- Download: [GitHub releases](https://github.com/TDSTOS/NexusSeasons-API/releases), see
  [Getting the jar](#getting-the-jar)

The API is one interface (`NexusSeasonsApi`), three snapshot interfaces (`SeasonInfo`, `EraInfo`, `QuotaInfo`), two
enums (`GateKind`, `SeasonPhase`) and four events. Everything else inside the NexusSeasons jar is obfuscated and not
meant to be called.

### Contents

- [Getting the jar](#getting-the-jar)
- [Adding it to your build](#adding-it-to-your-build)
- [Declaring the dependency](#declaring-the-dependency)
- [Getting the API instance](#getting-the-api-instance)
- [Methods](#methods)
- [Gate kinds and entries](#gate-kinds-and-entries)
- [Events](#events)
- [Threads](#threads)
- [Examples](#examples)
- [What happens when ...](#what-happens-when-)
- [Versioning](#versioning)

## Getting the jar

Download `nexusseasons-api-1.0.0.jar` from the
[Releases page](https://github.com/TDSTOS/NexusSeasons-API/releases) (release `v1.0.0`). Next to it you find
`nexusseasons-api-1.0.0-sources.jar` and `nexusseasons-api-1.0.0-javadoc.jar`; attach them in your IDE to get the
documentation while you type. The same Javadoc is online at
[tdstos.github.io/NexusSeasons-API](https://tdstos.github.io/NexusSeasons-API/), one folder per version (for example
`/1.0.0/`).

The jar name carries the version of the NexusSeasons release it came with. Use the newest one; within API version 1
a jar you compiled against keeps working with newer NexusSeasons versions (see [Versioning](#versioning)). The
examples below use `1.0.0`. NexusSeasons 1.0.1 did not change the API classes, so there is no API release 1.0.1:
the 1.0.0 jar is the current one. Its Javadoc describes 1.0.0; where 1.0.1 behaves differently, this README says so.

You only compile against this jar. **Do not put it into your own plugin jar.** At runtime the classes come from the
NexusSeasons plugin itself. If you shade a copy into your plugin, your copy is a different set of classes:
`NexusSeasonsApi.get()` fails with a message that says so, and your event listeners are never called. A shaded copy
can also break other, correctly built plugins on the same server, because the server may hand them your copy.

## Adding it to your build

Put the jar into a folder of your project, for example `libs/`. There is no Maven repository.

### Gradle (Kotlin DSL)

```kotlin
repositories {
    maven("https://repo.papermc.io/repository/maven-public/")
}

dependencies {
    compileOnly("io.papermc.paper:paper-api:1.21.4-R0.1-SNAPSHOT")
    compileOnly(files("libs/nexusseasons-api-1.0.0.jar"))
}
```

If you use the Shadow plugin, nothing else is needed: `compileOnly` dependencies are not shaded.

### Maven

Either point Maven at the file:

```xml
<dependency>
    <groupId>de.nexus</groupId>
    <artifactId>nexusseasons-api</artifactId>
    <version>1.0.0</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/libs/nexusseasons-api-1.0.0.jar</systemPath>
</dependency>
```

or install it into your local repository once

```text
mvn install:install-file -Dfile=libs/nexusseasons-api-1.0.0.jar -DgroupId=de.nexus -DartifactId=nexusseasons-api -Dversion=1.0.0 -Dpackaging=jar
```

and depend on it with scope `provided`:

```xml
<dependency>
    <groupId>de.nexus</groupId>
    <artifactId>nexusseasons-api</artifactId>
    <version>1.0.0</version>
    <scope>provided</scope>
</dependency>
```

Both scopes keep the jar out of the maven-shade-plugin. Do not add a relocation for `de.nexus.seasons.api`.

With the jar in your local Maven repository, Gradle can use it too: add `mavenLocal()` to `repositories` and
`compileOnly("de.nexus:nexusseasons-api:1.0.0")`.

## Declaring the dependency

NexusSeasons is a **Paper plugin** (it ships a `paper-plugin.yml`). How your plugin declares it depends on the kind
of plugin you write.

A Bukkit plugin (`plugin.yml`):

```yaml
softdepend: [NexusSeasons]   # or depend, if your plugin cannot work without it
```

Either entry makes sure NexusSeasons is enabled before your plugin. With `softdepend` your plugin also loads when
NexusSeasons is missing; then it must not touch any class of the API (see below).

A Paper plugin (`paper-plugin.yml`):

```yaml
dependencies:
  server:
    NexusSeasons:
      load: BEFORE          # NexusSeasons is enabled before your plugin
      required: false       # true if your plugin cannot work without it
      join-classpath: true  # without this your plugin cannot see the API classes
```

Paper plugins are isolated from each other: without `join-classpath: true` the first line that mentions an API type
fails with a `NoClassDefFoundError`, even when NexusSeasons is running.

## Getting the API instance

```java
if (getServer().getPluginManager().isPluginEnabled("NexusSeasons")) {
    NexusSeasonsApi api = NexusSeasonsApi.get();
}
```

Check `isPluginEnabled` before the first line of code that touches a class of the API. The classes live in the
NexusSeasons jar; without the plugin even loading a class of yours that mentions `NexusSeasonsApi` fails with a
`NoClassDefFoundError`. A common pattern is a small hook class that is only created after the check. Your main class
then has no API type in its fields or method signatures:

```java
public final class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        if (getServer().getPluginManager().isPluginEnabled("NexusSeasons")) {
            new SeasonsHook(this).register();   // the only class that mentions API types
        }
    }
}
```

`NexusSeasonsApi.get()` throws an `IllegalStateException` whose message tells you what is wrong: no server (for
example in a unit test), plugin not installed, plugin installed but not enabled, API classes loaded from a shaded copy
in another plugin (the message names that plugin), or enabled but the API is not registered (yet). The same instance
is registered with Bukkit's `ServicesManager`; `Bukkit.getServicesManager().load(NexusSeasonsApi.class)` returns it
too, or `null` instead of throwing.

NexusSeasons registers the API during its `onEnable`, as soon as season, gates and quotas are ready, and removes it
first thing in `onDisable`. A plugin that depends on NexusSeasons is enabled after the whole `onEnable` of NexusSeasons,
so it always finds the API ready. A kept instance stays safe to call after that but answers like a server
without a season. Do not keep it across a disable; `get()` is cheap.

## Methods

| Method | Thread | Result |
|---|---|---|
| `static int apiVersion()` | any | `1` in NexusSeasons 1.0.0 and 1.0.1 |
| `static NexusSeasonsApi get()` | any | the instance, or `IllegalStateException` with the reason |
| `Optional<SeasonInfo> currentSeason()` | any, never blocks | running or prepared season |
| `Optional<EraInfo> currentEra()` | any, never blocks | the era in force (only while the season runs) |
| `boolean isPaused()` | any, never blocks | season logic halted (broken template) |
| `boolean isLocked(GateKind kind, String entry)` | any, never blocks | locked for everybody by the current era |
| `boolean isLocked(Player player, GateKind kind, String entry)` | the player's thread | locked for this player |
| `OptionalInt levelCap(GateKind kind, String key)` | any, never blocks | highest allowed enchantment/effect level |
| `OptionalInt levelCap(Player player, GateKind kind, String key)` | the player's thread | same, with bypass |
| `Optional<QuotaInfo> quota(String id)` | any, never blocks | counter of one quota |
| `List<QuotaInfo> quotas()` | any, never blocks | all quotas in force, sorted by id |
| `CompletableFuture<Boolean> completeExternal(String id, String source)` | any, returns at once | `true` if newly set |

### currentSeason and currentEra

`currentSeason()` is the running (`ACTIVE`, `FINALE`) or prepared (`PREPARING`) season. It is empty without a season,
while the season is paused and after NexusSeasons was disabled. `SeasonInfo` is an immutable snapshot: `id()` (season
number, grows with every season), `template()` (file name in `plugins/NexusSeasons/seasons/` without `.yml`),
`name()` (MiniMessage), `phase()`, `startedAt()`, `era()`, `eraStartedAt()`, `eras()` (all eras in order),
`nextEra()` and `nextEraAt()`. `nextEraAt()` is only known when the unlock condition depends on time (`after`, `at`);
for events, commands or community goals it is empty.

`currentEra()` is the era in force. A prepared season has none yet (nothing applies before `/nseasons start`); its
`SeasonInfo.era()` is the first era that the start will switch on. `EraInfo`: `id()`, `display()` (MiniMessage, turn
it into a component with `MiniMessage.miniMessage().deserialize(...)`), `index()` (from 0) and `last()`.

`SeasonPhase` has the constants `PREPARING`, `ACTIVE`, `FINALE` and `ARCHIVED`; `running()` is `true` for `ACTIVE`
and `FINALE`.

Compare snapshots by `id()`; `equals` is not defined.

### isLocked and levelCap

- `isLocked(kind, entry)` answers whether the **current era** locks the entry for everybody. Personal conditions
  (`requires`: advancement, playtime, permission) and bypass permissions do not count here.
- `isLocked(player, kind, entry)` answers exactly what NexusSeasons would decide for an action of this player: era
  lock, then personal conditions, with the bypass permissions `nexusseasons.bypass.<kind>` and
  `nexusseasons.bypass.*`. It reads the player's advancements, statistics and permissions, so it may only be called
  on the thread that owns the player; elsewhere it throws an `IllegalStateException`. It never calls a
  `SeasonGateBlockEvent`.
- For `ENCHANT_CAP` and `POTION_CAP`, "locked" means that even level 1 is forbidden (cap `0`). `levelCap` returns the
  cap itself: empty means no limit (also with bypass, without a running season and while paused), `0` means forbidden.
  `levelCap` with any other kind throws an `IllegalArgumentException`.
- An entry that does not fit the kind (unknown material, unknown dimension, empty key) throws an
  `IllegalArgumentException`; `null` arguments throw a `NullPointerException`.

### quota and quotas

A quota applies from the first era that lists it until the end of the season. `QuotaInfo`: `id()`, `item()`,
`max()` (file value plus admin corrections), `issued()`, `freed()` (released by destruction with
`release-on-destroy` or by an admin), `pending()` (reservations of items being created right now), `used()`
(`issued - freed + pending`, never above `max()` from the plugin's own issues), `remaining()`, `exhausted()` and
`releaseOnDestroy()`. After a start or a season change NexusSeasons loads the counters from the database for a moment;
until then both methods are empty. A quota id that does not match `[a-z0-9_-]{1,32}` throws an
`IllegalArgumentException`.

### completeExternal

```yaml
# seasons/<template>.yml, one entry per era (here the nether-age of classic-smp)
eras:
  nether-age:
    unlock-next:
      any:
        - after: 7d
        - external: wither-hunt
```

`completeExternal("wither-hunt", "myplugin")` does the same as `/nseasons condition complete wither-hunt`: it stores
the event `external:wither-hunt` for the running season (it holds until the season ends) and writes the audit entry
`condition.complete` with the actor `api:myplugin`. An era whose `unlock-next` waits for it switches shortly after.

- `id` must match `[a-z0-9_-]{1,64}` (the id from the season file), `source` must match `[a-z0-9_-]{1,32}` (use the
  name of your plugin in lower case). Anything else throws an `IllegalArgumentException`.
- The future completes with `true` when the event was newly set and `false` when it was already set in this season,
  no season is running (`ACTIVE` or `FINALE`) or no condition of the running template uses the id. It completes
  exceptionally with an `IllegalStateException` when the database cannot be written or NexusSeasons is disabled.
- An id that no condition of the running template uses is not stored and writes no audit entry. This covers typos and
  ids that a template only gets later through a reload: complete them again once the template uses them. So `false`
  does not always mean "already done"; `/nseasons condition list` shows which ids the running season knows.

## Gate kinds and entries

| `GateKind` | Season file key | Entry | Normalized in events |
|---|---|---|---|
| `DIMENSION` | `dimension` | `NORMAL`, `NETHER`, `THE_END` (also `overworld`, `nether`, `end`) | `THE_END` |
| `CRAFT` | `craft` | material of the result, with or without `minecraft:` | `NETHERITE_INGOT` |
| `EQUIP` | `equip` | material | `ELYTRA` |
| `USE` | `use` | material | `ENDER_PEARL` |
| `ENCHANT_CAP` | `enchant-cap` | enchantment key, `minecraft:` if no namespace | `minecraft:mending` |
| `POTION_CAP` | `potion-cap` | effect key, level from 1 (Strength II is level 2) | `minecraft:strength` |
| `BOSS` | `boss` | entity type, `WITHER` or `ENDER_DRAGON` | `WITHER` |

Case does not matter in queries. `GateKind.key()` is the key in the season file and the last part of the bypass
permission; `GateKind.byKey("enchant-cap")` goes the other way (`null` for an unknown key). `hasLevels()` is `true`
for `ENCHANT_CAP` and `POTION_CAP`. The world border is not a gate.

## Events

| Event | When | Thread | Getters |
|---|---|---|---|
| `SeasonEraChangeEvent` | a new era applies: season start, condition met, `era next`, `era set` | global | `getSeason()`, `getPreviousEra()`, `getEra()`, `getCause()`, `getReason()` |
| `SeasonGateBlockEvent` | a gate is about to stop a player; **cancellable** | where the gate applies | `getPlayer()`, `getKind()`, `getEntry()`, `getReason()`, `getUnlockEra()` |
| `SeasonQuotaIssueEvent` | a quota copy got a new serial number | where the number was issued | `getQuota()`, `getSerial()`, `getNumber()`, `getItem()`, `getSource()`, `getHolder()` |
| `SeasonResetEvent` | season end and reset: `PLANNED`, `DONE`, `FAILED` | global | `getStage()`, `getSeasonId()`, `getNextSeasonId()`, `getNextTemplate()`, `getFailedStep()`, `getFailure()` |

All four are in `de.nexus.seasons.api.event`. Getters that may have no value return an `Optional`:
`getPreviousEra()`, `getReason()` of the era change, `getUnlockEra()`, `getHolder()`, `getFailedStep()` and
`getFailure()`.

Rules for all four:

- **Notifications.** What the event reports is already stored. Only `SeasonGateBlockEvent` can be cancelled; it comes
  before the gate acts and decides about it.
- **Synchronous.** `SeasonEraChangeEvent` and `SeasonResetEvent` come on the global thread: the server thread on
  Paper, the global region thread on Folia. On Folia a listener must not touch worlds, entities or inventories there;
  schedule such work with the entity or region scheduler. `SeasonGateBlockEvent` and `SeasonQuotaIssueEvent` come on
  the thread that owns the player or region where it happens (Paper: the server thread). Should an issue ever run on
  a thread that is not a server thread, its event is asynchronous (`isAsynchronous()`), because Paper and Folia refuse
  a synchronous event from such a thread.
- **In order.** The era changes of a season come in the order they were stored.
- **At most once.** Every event (except the gate event, see below) is called at most once and never later. If the
  server crashes between storing the change and the event, the event is lost. If your plugin must not miss anything,
  compare when it starts: `currentSeason()`, `currentEra()`, `quotas()`.
- **Loading is not changing.** A season that keeps running over a restart calls no `SeasonEraChangeEvent`; neither do
  pause, resume, reload and the season end (that is `SeasonResetEvent` with `PLANNED`).
- **Only with listeners.** NexusSeasons creates an event object only when at least one listener is registered for it.

### SeasonEraChangeEvent

`getCause()` is `START` (the first era begins, `getPreviousEra()` is empty), `CONDITION` (the `unlock-next` of the
previous era is met, including `external`), `COMMAND` (`/nseasons era next` or the dashboard button; the reason is
`dashboard` then) or `SET` (`/nseasons era set`, also backwards). Gates, quotas and rates of the new era already apply;
the `on-enter` actions (title, broadcast, commands, webhook) run after the event.

Since 1.0.1 a second `/nseasons era next` during a running change waits and runs right after it, so two quick commands
call the event twice with `COMMAND`, one era apart (before, the second command was refused).

### SeasonGateBlockEvent

The event comes after NexusSeasons found that a gate applies to a player and before it stops the action and shows the
action bar message. **Cancelling lets the player through this one time**, as if they had the bypass permission, and
no message is sent. The next check asks again.

- `getReason()`: `ERA_LOCKED` (the era locks the entry; for caps: the level is above the cap) or `REQUIREMENT` (the
  era allows it but the player lacks the personal condition). `getUnlockEra()` names the first later era in which the
  era lock is gone; it is empty for `REQUIREMENT` and when the gate stays until the end of the season.
- Only players. Items in portals, crafters without a player and chest loot never call it. Players with a bypass
  permission never call it either.
- It comes once per check that would stop the player, so it can come again and again for the same situation: the
  dimension guard checks a player in a locked dimension every `gates.guard-interval` ticks (default 10) for as long as
  it would send them back, on Folia it also comes when a player steps into a locked portal and then, since 1.0.1, at
  most once per second while they stay in it (in 1.0.0: on every tick; in between, the last answer counts: after a
  cancelled event the player keeps getting through), and prepare events (crafting table, anvil, enchanting table) come on every change in the window. Decide
  fast and consistently.
- It does not come when nothing would be stopped: a teleport by command that `gates.command-teleports` lets through,
  a player who may stay in the locked world after such a teleport, a wither skeleton skull that does not complete a
  wither, and the guard's search for an allowed world to send a player to.
- For enchantment and potion caps with several entries above the cap (an item with two capped enchantments), the
  action goes through uncapped only if every one of them is cancelled. Loot from the Trial Chambers vault is capped
  without an event.

### SeasonQuotaIssueEvent

Comes for every new serial number: `getSource()` is one of `CRAFT`, `CRAFTER`, `LOOT`, `ITEM_FRAME`, `MOB_DROP`,
`BLOCK_DROP`, `TRADE`, `ADOPTED` (an unnumbered copy from before the installation at first contact) and `ADMIN`.
`getQuota()` is the counter right after this issue, taken while NexusSeasons still holds the counter, so an issue
running at the same time in another Folia region does not show up in it. `exhausted()` counts open reservations
(`pending()`) like `used()` does: it can already be `true` while another player is still crafting the last copy.
`issued() - freed() >= max()` tells that this very issue took the last place. Numbers
that NexusSeasons only records because the database did not know them (`RECOVERED`) call no event. If another plugin
cancels the event that would have created the item (for example the craft), NexusSeasons takes the number back
(`quota.revoke` in the audit log); API version 1 does not report that.

### SeasonResetEvent

- `PLANNED`: `/nseasons end` was confirmed, the old season is archived, the next one is prepared and
  `reset-pending.json` is written. If the plan needs a restart, the shutdown countdown starts now.
- `DONE`: every step is done or skipped; the new season may start. Usually in the first tick after the server
  started, once all plugins are enabled.
- `FAILED`: a step failed or is uncertain and waits for `/nseasons reset retry|skip <step>`; the new season stays
  `PREPARING`. `getFailedStep()` is the step id for that command, `getFailure()` the message from the log. It comes
  every time the reset stops, also after a `retry` that fails again and after a restart.

A cancelled reset (`/nseasons reset cancel`) calls no event in API version 1.

## Threads

- `currentSeason`, `currentEra`, `isPaused`, `isLocked(kind, entry)`, `levelCap(kind, key)`, `quota` and `quotas` can
  be called from **any thread**: the server thread, a Folia region or entity thread, the global region thread, an
  asynchronous task or a thread of your own. They read the in-memory state of NexusSeasons and never block.
- `isLocked(player, ...)` and `levelCap(player, ...)` only on the thread that owns the player: the server thread on
  Paper, the player's entity thread on Folia (an event handler for that player, or `player.getScheduler().run(...)`).
- `completeExternal` returns at once; the future completes on a thread of NexusSeasons (database or global thread),
  and callbacks you attach before that run there. Keep them short, never block in them and do not call the Bukkit API
  on worlds, players or inventories there. Switch threads yourself:

  ```java
  api.completeExternal("wither-hunt", "myplugin").thenAcceptAsync(fresh -> {
      // global thread (Paper: server thread)
  }, task -> Bukkit.getGlobalRegionScheduler().execute(plugin, task));
  ```

- The events: see the table above.

## Examples

### Show the era on a scoreboard line

```java
NexusSeasonsApi api = NexusSeasonsApi.get();
String line = api.currentEra()
        .map(era -> MiniMessage.miniMessage().stripTags(era.display()))
        .orElse(api.isPaused() ? "paused" : "no season");
```

### Let a quest plugin open the next era

```java
public final class QuestHook {

    private final NexusSeasonsApi api = NexusSeasonsApi.get();

    /** Called when the community quest is finished; any thread. */
    public void communityQuestDone() {
        api.completeExternal("community-quest", "quests").whenComplete((fresh, error) -> {
            if (error != null) {
                logger.warning("Could not complete community-quest: " + error);
            }
        });
    }
}
```

### Let event participants into the Nether early

```java
public final class EventGateListener implements Listener {

    private final Set<UUID> participants = ConcurrentHashMap.newKeySet();

    @EventHandler
    public void onGate(SeasonGateBlockEvent event) {
        if (event.getKind() == GateKind.DIMENSION && event.getEntry().equals("NETHER")
                && participants.contains(event.getPlayer().getUniqueId())) {
            event.setCancelled(true);   // NexusSeasons lets them through, without a message
        }
    }
}
```

### Announce the last copy of a quota

```java
@EventHandler
public void onIssue(SeasonQuotaIssueEvent event) {
    if (event.getQuota().exhausted()) {
        // Paper: server thread; Folia: region thread of the item. Hand off to the global thread for a broadcast.
        Bukkit.getGlobalRegionScheduler().execute(plugin, () -> Bukkit.broadcast(Component.text(
                event.getItem() + " #" + event.getNumber() + " was found - the quota is exhausted")));
    }
}
```

### React to the end of a season

```java
@EventHandler
public void onReset(SeasonResetEvent event) {
    switch (event.getStage()) {
        case PLANNED -> backupMyData(event.getSeasonId());
        case DONE -> prepareFor(event.getNextSeasonId(), event.getNextTemplate());
        case FAILED -> logger.warning("Reset waits at " + event.getFailedStep().orElse("?"));
        default -> { }
    }
}
```

## What happens when ...

- **... NexusSeasons is missing?** `isPluginEnabled("NexusSeasons")` is `false`. Do not touch any API class; with
  `softdepend` (or `required: false`) your plugin still loads.
- **... no season runs?** `currentSeason()` and `currentEra()` are empty, `isLocked` is `false`, `quotas()` is empty,
  `completeExternal` completes with `false`, and no gate or quota event comes.
- **... the season is only prepared?** `currentSeason()` shows it with `PREPARING`, `currentEra()` is empty and nothing
  is locked or limited until `/nseasons start`; the start calls `SeasonEraChangeEvent` with `START`.
- **... the season is paused** (template missing or broken)? `isPaused()` is `true`, `currentSeason()` is empty and
  nothing applies until a reload fixes the template.
- **... `/nseasons reload`?** The instance stays the same; the next query sees the new templates. No event.
- **... NexusSeasons is disabled?** The API is unregistered first. A kept instance answers like a server without a
  season, and `completeExternal` fails with an `IllegalStateException`.
- **... the server crashes during an era change?** After the restart the season is in the stored state; an event that
  had not been called yet is lost. Compare with `currentEra()` when your plugin starts.

## Versioning

`NexusSeasonsApi.apiVersion()` is `1` in NexusSeasons 1.0.0 and 1.0.1. The API is only ever extended, never broken: methods,
events and enum constants are added, nothing is removed or changed. Check `apiVersion()` before you use something
newer than version 1. Enums can get new constants, so a `switch` over them needs a `default` branch. The interfaces are
implemented by NexusSeasons only; do not implement them yourself. Every public type in the API carries `@since`.

Releases in this repository are tagged `v<version>` (the first one is `v1.0.0`) and carry the three API jars of that
NexusSeasons version. A NexusSeasons version that leaves the API classes unchanged gets no release here (1.0.1 is
one); changes in behavior that matter to API users are described above with the version they came in and in the
[changelog](CHANGELOG.md).
