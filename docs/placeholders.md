# Placeholders

NexusSeasons registers the PlaceholderAPI expansion `nexusseasons` when [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) is installed. Nothing has to be downloaded with `/papi ecloud`: the expansion ships inside the plugin, survives `/papi reload` and is registered again if PlaceholderAPI is enabled after NexusSeasons. Without PlaceholderAPI the rest of the plugin works as usual; the console says so once at startup.

Placeholders work from any thread, so TAB, scoreboard plugins and holograms can request them asynchronously, also on Folia. Names are not case sensitive: `%nexusseasons_ERA%` is the same as `%nexusseasons_era%`.

## Output

- Values are **plain text** without colors. Color them in the plugin that shows them.
- Only the `_display` placeholders keep the colors of the display name from the season template. They use legacy color codes with `§` (hex colors as `§x§r§r§g§g§b§b`), which TAB, scoreboard and hologram plugins understand.
- Numbers, factors and times follow the language from `config.yml` (`messages_en.yml` or `messages_de.yml`): `1.5×` in English, `1,5×` in German. The `_raw` rate placeholders always use a dot, for math in other plugins.
- A placeholder without a value shows `placeholder.none` from the messages file (default `-`; set it to `""` to show nothing). Numbers show `0`, `time_left_seconds` shows `-1`, true/false placeholders show `false`.
- An unknown placeholder, quota id, rate area, gate type or entry is left as it is (PlaceholderAPI shows `%nexusseasons_...%` unchanged), so typos are easy to spot.

## Season and era

Era placeholders need a running season (`active` or `finale`). A prepared season (after a reset, before `/nseasons start`) has a name, number and template, but no current era yet. While the season is paused (for example because its template has an error) the number and template are still shown.

The examples use the bundled `classic-smp` template in its first era.

| Placeholder | Example | Description |
|---|---|---|
| `%nexusseasons_era%` | `stone-age` | id of the current era |
| `%nexusseasons_era_name%` | `Era I – Stone Age` | display name of the current era, plain text |
| `%nexusseasons_era_display%` | `§7Era I – Stone Age` | display name of the current era with its colors |
| `%nexusseasons_era_number%` | `1` | position of the current era, starting at 1; `0` without a running season |
| `%nexusseasons_era_count%` | `4` | number of eras in the season |
| `%nexusseasons_next_era%` | `nether-age` | id of the next era; `-` in the last era |
| `%nexusseasons_next_era_name%` | `Era II – Nether` | display name of the next era, plain text |
| `%nexusseasons_next_era_display%` | `§cEra II – Nether` | display name of the next era with its colors |
| `%nexusseasons_time_left%` | `2d 04:12:09` | time until the next era, in the format of `time.*` in the messages file; `-` if the next era has no fixed time (an admin, a boss kill or a community goal starts it) |
| `%nexusseasons_time_left_seconds%` | `187929` | the same in whole seconds, rounded up; `-1` without a fixed time |
| `%nexusseasons_unlocks_next%` | `The Nether, Diamond Boots, Diamond Chestplate +4 more` | what the next era unlocks: gates that open and caps that rise, at most three names, then `placeholder.unlocks-more`; `nothing new` if no gate opens |
| `%nexusseasons_season%` | `Classic SMP` | name of the season, plain text |
| `%nexusseasons_season_display%` | `§6Classic SMP` | name of the season with its colors |
| `%nexusseasons_season_id%` | `7` | season number; `0` without a season |
| `%nexusseasons_season_template%` | `classic-smp` | template id of the season |
| `%nexusseasons_state%` | `active` | `none`, `preparing`, `active`, `finale`, `archived` or `paused`, for conditions in other plugins |
| `%nexusseasons_state_display%` | `Running` | the state in the server language (`placeholder.state.*`) |
| `%nexusseasons_paused%` | `false` | `true` while the season logic is paused |

## Quotas

`<id>` is the quota id from the template, for example `elytra` or `dragon-egg` (in `classic-smp` both start in the End era). A dash and an underscore are the same (`dragon_egg`), as long as that leaves only one quota.

| Placeholder | Example | Description |
|---|---|---|
| `%nexusseasons_quota_<id>_used%` | `3` | copies that exist or are reserved right now |
| `%nexusseasons_quota_<id>_max%` | `5` | the limit, including corrections with `/nseasons quota <id> add` |
| `%nexusseasons_quota_<id>_remaining%` | `2` | how many can still come into existence |

A quota that a loaded template knows but that does not apply right now (no running season, or it starts in a later era) shows `0` for all three.

## Rates

`<area>` is one of `ore`, `chest-loot`, `mob-drops` and `xp` (or `chest_loot`, `mob_drops`). The value is the default factor of the area in the current era, without the catch-up bonus of a player. Without a running season, or in an era without `rates`, it is `1`.

| Placeholder | Example | Description |
|---|---|---|
| `%nexusseasons_rate_<area>%` | `0.75×` | default factor of the area, for example `%nexusseasons_rate_ore%` |
| `%nexusseasons_rate_<area>_raw%` | `0.75` | the same as a number with a dot, in every language |

## Gates

`<type>` is one of `dimension`, `craft`, `equip`, `use`, `enchant-cap`, `potion-cap` and `boss` (`enchant_cap` and `potion_cap` work too). `<entry>` is written like in the template, in lower case:

- `dimension`: `nether`, `the_end` (or `end`), `overworld`;
- `craft`, `equip`, `use`: an item name such as `elytra` or `netherite_chestplate`;
- `enchant-cap`, `potion-cap`: an enchantment or effect such as `mending` or `minecraft:strength`. These count as locked only when the era forbids them completely (cap `0`); a cap of 1 or more is not a lock;
- `boss`: `wither` or `ender_dragon`.

| Placeholder | Example | Description |
|---|---|---|
| `%nexusseasons_locked_<type>_<entry>%` | `true` | `true` if the current era locks the entry, for example `%nexusseasons_locked_dimension_the_end%` or `%nexusseasons_locked_equip_elytra%` |

For a player, a bypass permission (`nexusseasons.bypass.<type>` or `nexusseasons.bypass.*`) makes the value `false`. Without a player (console, global placeholders in TAB) the value is the same for everyone. Personal conditions (`requires`: advancement, playtime, permission) are not part of this placeholder; `/nseasons` shows them per player.

## Catch-up bonus

These need a player. Without one (console) they show `false` and `-`.

| Placeholder | Example | Description |
|---|---|---|
| `%nexusseasons_catchup_active%` | `true` | `true` while the player's catch-up bonus applies |
| `%nexusseasons_catchup_time_left%` | `04:30:00` | bonus playtime left while the bonus runs (also while `catch-up.enabled` is off); `-` without a limit, after it ended or if the player never had one |

## Messages

The texts come from `messages_en.yml` and `messages_de.yml`, section `placeholder`:

| Key | English | German |
|---|---|---|
| `placeholder.none` | `-` | `-` |
| `placeholder.separator` | `, ` | `, ` |
| `placeholder.unlocks-none` | `nothing new` | `nichts Neues` |
| `placeholder.unlocks-more` | ` +<count> more` | ` +<count> weitere` |
| `placeholder.state.<state>` | `No season`, `Preparing`, `Running`, `Finale`, `Archived`, `Paused` | `Keine Saison`, `In Vorbereitung`, `Läuft`, `Finale`, `Archiviert`, `Angehalten` |

Times use `time.days`, `time.hours` and `time.minutes`, factors use `rate.factor`, dimension names use `gate.dimension.*`. MiniMessage tags in these texts are removed, since the placeholders are plain text.
