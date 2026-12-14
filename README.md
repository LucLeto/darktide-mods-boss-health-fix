# darktide-mods-boss-health-fix

> **Retired.** Darktide 1.14.0 fixed the boss health bar crash this mod was written for, and every player is on 1.14.0 or later. You can uninstall it. Keep it only if you use RecolorBossHealthBars 2.4 and want to avoid its error spam on leftover boss entries (see [Status in Darktide 1.14.0](#status-in-darktide-1140)). Version 1.0.2 only brings the in-game description up to date for 1.14.0, with no code changes. After that, the mod gets no further updates.

Boss Health Fix is a small defensive mod for the vanilla boss health bar. Before each update of the bar, it removes boss entries whose boss is already gone. The game itself never removes these entries.

Up to Darktide 1.13.4, such an entry crashed the game, mostly on non-host clients, when several bosses died or despawned in quick succession, for example in late Mortis Trials waves. Up to 1.13.2 the crash read:

```text
.../ui/hud/elements/boss_health/hud_element_boss_health.lua:258:
Cannot access property "current_health_percent" on destroyed object of type HuskHealthExtension
```

Hotfix 1.13.3 only partly fixed it. From 1.13.3 to 1.13.4 the same situation crashed with:

```text
.../ui/hud/elements/boss_health/hud_element_boss_health.lua:279:
Cannot access property "boss_is_depleted_interrupter" on destroyed object of type BossExtension
```

## Status in Darktide 1.14.0

- **The crash is fixed in 1.14.0.** The patch notes don't mention it. The boss health bar now only reads a boss's data while that boss is still alive, and it looks up the health and toughness data fresh every frame. A stale entry no longer crashes the game.
- **The stale entries themselves still happen.** The game still never removes them. In 1.14.0 such an entry stays on the bar list as a ghost:
  - It is shown as a frozen bar while the boss's ragdoll exists, or not at all after a despawn.
  - It takes up one of the bar slots and shifts the layout. For example, a single real boss gets the small double-bar layout.
  - It keeps the boss health bar active after every real boss is gone.
- **Other boss bar mods can still trip over them.** RecolorBossHealthBars 2.4 reads the health data of every listed boss without checking that it still exists. On a ghost entry it raises an error every frame. DMF catches it, so the game doesn't crash, but the error is reported in the log, in chat and as a notification.

So since 1.14.0, Boss Health Fix no longer prevents a game crash. It cleans up ghost entries and keeps them away from other mods that read the boss health bar. All of this is worked out from the game's source code. It was also replayed in a local test harness that runs the game's own boss health bar code for 1.13.2, 1.13.4 and 1.14.0; the harness is not part of this repository. It has not been confirmed in game yet.

## What goes wrong

The boss health bar keeps one entry per boss. It removes an entry only when that boss's `boss_encounter_end` event fires, which happens when the boss's data is removed.

Since Darktide 1.13 the bar can hold more bosses than it shows: up to 1.13.4 two visible bars, since 1.14.0 six, plus a queue. Each time a boss's encounter ends, the game takes the next boss from the queue. If that boss is already dead, it is dropped, and a bar slot stays free while other bosses are still queued.

If one of those queued bosses is then removed while the game still counts it as alive, its own `boss_encounter_end` event promotes it into the free slot. Its data is removed right after that. That event was the only thing that could have removed the entry, so the entry stays behind. This happens in two cases:
- the boss despawns;
- the boss dies on a client and is removed before the client has seen its death.

Up to 1.13.4 the next update read the removed data and crashed. Since 1.14.0 the entry stays as a ghost (see above). A boss that announces its encounter more than once, such as a Daemonhost waking up, can also end up queued twice and promote itself in the same way.

How often this can happen depends on how many bosses are around:
- The queue is only used when more bosses are active than there are bars: from the 3rd boss up to 1.13.4, and from the 7th in vanilla 1.14.0.
- With RecolorBossHealthBars the threshold is its lines × columns setting + 1. The default 3 × 4 gives 13.
- The Twins and the ritual Daemonhost have a higher bar priority and push other bosses into the queue.

On the host, a killed boss counts as dead at once. There, only despawns can cause a ghost entry, and those ghosts are never drawn. Visible ghost bars need a non-host client.

## What the mod does

- Hooks `HudElementBossHealth.update` and runs before the original update and before any other mod's `hook_safe` on it.
- Treats a boss entry as stale only when the boss is no longer in `HEALTH_ALIVE` **and** its `health_system` extension is gone. A boss that has just been killed and is still playing its death animation keeps its bar, as in vanilla.
- The game always removes a boss's boss extension together with its health extension, so the same check also catches entries whose `BossExtension` was destroyed.
- Removes stale entries from the visible bars and from the boss queue. The remaining bars keep their order. When the last visible bar is removed, the boss HUD is hidden, the same way vanilla hides it.
- Never promotes queued bosses itself; that stays with the game's own `boss_encounter_end` handling.
- Never wraps the vanilla update in `pcall`, so unrelated errors are still reported.

Every removal is logged as a warning (`Removing stale active boss HUD target ...` / `Removing stale queued boss HUD target ...`). DMF writes warnings to the console log and, with the default DMF logging setting, also shows them in chat. This lets you check whether the mod was needed.

## Compatibility

No special integration is needed. Healthbars, NumericUI and RecolorBossHealthBars extend the boss health bar through `hook_safe`. DMF always runs `hook_safe` after the original update and after every regular hook, so these mods see the cleaned-up state. The position of Boss Health Fix in `mod_load_order.txt` does not matter for them.

- **RecolorBossHealthBars** (2.4) is the mod that still benefits. Without Boss Health Fix, a ghost entry makes it report an error every frame.
- **Healthbars** and **NumericUI** (26.12.08 and later) look up boss data safely and do not depend on Boss Health Fix.

Load order could only matter for a mod that wraps the boss health bar's `update` with a regular `mod:hook` and reads a boss's health before calling the original. No such mod is known.

## Testing

Solo Play is not a reliable test, because the host only gets invisible ghost entries from despawns. Join someone else's game as a client and play the late waves of Mortis Trials, or Havoc with the Twins, with several monstrosities alive at once. Disabling the mod in the mod options turns the hook off, which gives you a vanilla control run.

## Retirement

The mod is retired as of Darktide 1.14.0. The bug was reported to Fatshark: [Client crash in Mortis Trials when boss HUD accesses destroyed HuskHealthExtension](https://forums.fatsharkgames.com/t/client-crash-in-mortis-trials-when-boss-hud-accesses-destroyed-huskhealthextension/126442). Hotfix 1.13.3 fixed only the health extension part. Darktide 1.14.0 fixed the crash, but not the stale entries.

It is safe to uninstall the mod on 1.14.0 or later, because it no longer prevents any crash. What you lose:
- the cleanup of rare stale bars;
- with RecolorBossHealthBars 2.4, the protection from its error spam on those entries.

Even that remaining benefit goes away once both of these hold:

1. The game no longer lets a queued boss promote itself while it is being removed, or no longer queues the same boss twice.
2. RecolorBossHealthBars checks that a boss's health data still exists before reading it.

If you still get one of the crashes above on 1.14.0 or later, please open an issue with your crash log.

The mod stores no settings or data, so you can simply disable or uninstall it.
