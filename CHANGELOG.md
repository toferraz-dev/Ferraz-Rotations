# Changelog

Player-facing changes to the Ferraz rotations, newest first. Each entry names the rotation and the version that shipped it.

## 2026-12-31

### Feral · Mythic+ · v29.0.0
- Changed: with *Auto Burst* off, Tiger's Fury now always waits for you to press Incarnation while it is ready, with no time limit. Before, entering combat with an Incarnation left unused for a while still spent Tiger's Fury alone.
- Fixed: with *Auto Burst* on, Tiger's Fury could also go out alone at the very start of a pull.

### Feral · Mythic+ · v28.0.0
- Changed: with *Auto Burst* off, Tiger's Fury now waits for you to press Incarnation once it is ready, and goes out right after it. If you keep Incarnation for more than about 30 seconds, Tiger's Fury goes back to being used normally. Before, it was spent alone while Incarnation was ready.

### Feral · Mythic+ · v27.0.0
- Fixed: Tiger's Fury could go out alone when Incarnation was ready but could not be used yet, for example on a pull about to end or while out of melee range. Incarnation then had to wait for the next one. The two now go out together.
- Changed: Tiger's Fury is now saved when Incarnation comes back within 25 seconds (was 20). On a pull too short for Incarnation it is kept for the next pull, for up to about 30 seconds.

### Feral · Mythic+ · v26.0.0
- Changed: Tiger's Fury is now saved when Incarnation comes back within 20 seconds (was 10), so it is ready to open the next burst.

### Feral · Mythic+ · v25.0.0
- Changed: on-use trinkets and the combat potion are now only used while Incarnation is up. Before, they could go out a few seconds ahead of it, or at the end of a pull without it. *Trinkets - Only In Burst* off still spends trinkets on cooldown.
- Changed: the default survival settings now react later, so fewer attacks are given up: Barkskin at 50% health (was 60) and 40% predicted (was 50), Survival Instincts at 35% (was 45) and 30% predicted (was 40), panic Bear Form at 20% (was 30) and Thorn Bloom at 15% (was 40). Raise them in *Survival* if you die with a defensive ready. Sliders you moved yourself keep your value.

### Feral · Mythic+ · v24.1.0
- Changed: the instant Regrowth from Predatory Swiftness is now an emergency heal on yourself, at or below 20% health, solo or in a group. It was 80% solo and 50% in a group, and each one costs an attack. The two old sliders are replaced by one, *Regrowth (Predatory Swiftness) - HP %*, so values you had saved in them no longer apply.

### Feral · Mythic+ · v24.0.0
- Fixed: Ravage was still being lost to Swipe or Primal Wrath in real keys. The change in version 23 was not enough, and a new approach now keeps any other ability from being pressed over it.

### Feral · Mythic+ · v23.0.0
- Fixed: Ravage could still be lost to the next ability, most often Swipe, when Apex Predator's Craving made it free below 5 combo points. Ravage is now treated as a normal ability, so nothing else is pressed in the same moment. Version 22 only fixed the Primal Wrath half of this.

### Feral · Mythic+ · v22.0.0
- Fixed: in packs, Primal Wrath often replaced a Ravage that was already queued. Ravage stayed unused and the combo points went into a Primal Wrath on enemies that already had a fresh Rip. In a +20 log this was close to half of all Primal Wraths. Ravage now goes out as soon as it is chosen.
- Changed: with a fresh Rip on the pack, Primal Wrath is only used as a spare finisher when your target is out of melee range.

## 2026-12-30

### Feral · Mythic+ · v21.0.0
- Changed: Thorn Bloom (racial) is now kept as a heal. It is only used when your health is at or below 40%, on any number of targets, instead of on cooldown in packs. Set the new *Thorn Bloom (Racial) - HP %* slider to change it.

### Feral · Mythic+ · v20.1.0
- Changed: *Spread Rake* is now on by default. On pulls of 3 or more enemies your target will change by itself. Turn it off in *Damage* when one enemy has to die first.

### Feral · Mythic+ · v20.0.0
- Fixed: *Spread Rake* almost never found a moment to swap. It was off during Incarnation and in the last 15 seconds of a pull, which together cover most of a normal one. It now also works during Incarnation and until the pull has 8 seconds left. In SimulationCraft this is worth about 2% on a 30 second pull of 5 enemies, where the old rules gave nothing.
- Fixed: *Spread Rake* also did not swap when any enemy outside the pull stood within 20 yards, or on boss-level training dummies. It now swaps in both cases, and if it lands on an enemy out of melee or outside the pull it swaps again without attacking it.
- Changed: *Combat Potion - Min Targets* now defaults to 5 (was 3), so the potion waits for a bigger pack. Bosses and long-lived targets still get it at any count. If you moved that slider yourself, your value stays.

### Feral · Mythic+ · v19.1.0
- New option: *Incapacitating Roar - Auto Use*, on by default. Turn it off to cast Incapacitating Roar yourself.

### Guardian · Mythic+ · v16.1.0
- New option: *Incapacitating Roar - Auto Use*, on by default. Turn it off to cast Incapacitating Roar yourself.

### Restoration · Mythic+ · v42.1.0
- New option: *Incapacitating Roar - Auto Use*, on by default. Turn it off to cast Incapacitating Roar yourself.

### Restoration · Raid · v33.1.0
- New option: *Incapacitating Roar - Auto Use*, on by default. Turn it off to cast Incapacitating Roar yourself.

### Feral · Mythic+ · v19.0.0
- New recommended build: Rip and Tear replaces Hunger for Battle, and Tiger Dash replaces Wild Charge. Still Incarnation. In SimulationCraft it is worth about 2.5% on one target, 4.8% on five and 1% over a dungeon route. Copy the new string from *Talents*.
- Changed: on a single target Rip is only refreshed when it is about to run out, no longer early just because Tiger's Fury is up. That leaves about 3 more Ferocious Bites per 5 minute fight for the same damage.
- New option, off by default: *Spread Rake* swaps your target on big pulls until 4 enemies carry your Rake. In SimulationCraft it is worth about 1 to 2% on 3 to 8 targets that live for the whole fight, and nothing over a normal dungeon route. It changes your priority target, so turn it on only for pulls where that does not matter.

### Balance · Raid · v19.0.0
- Fixed: Force of Nature and Convoke the Spirits were saved for Celestial Alignment and lost casts. Force of Nature now goes out on cooldown and Convoke inside every Harmony of the Grove window. In SimulationCraft this is worth about 6 to 9% damage from 1 to 6 targets.
- Fixed: holding your cooldowns, or moving while Celestial Alignment was ready, left the rotation stuck in its opener. The opener is gone; Force of Nature and Celestial Alignment now also go out on the move.
- New: Mark of the Wild is reapplied in combat when you or a living ally in range is missing it, for example after a battle res. It waits outside the burst window.
- Removed: Sunseeker Mushroom casts (it is passive) and Remove Corruption with its Devouring Rift option (this build does not have the spell).

### Balance · Mythic+ · v21.0.0
- Changed: trinkets and the combat potion no longer wait for the global cooldown.
- New: Mark of the Wild is reapplied in combat when you or a living ally in range is missing it, for example after a battle res. It waits outside the burst window.

### Guardian · Mythic+ · v16.0.0
- Fixed: Barkskin and Survival Instincts no longer go out one right after the other at low health. They take turns to cover more time, and only stack at 30% health or less (new slider *Defensives - Stack Below HP*). A predicted big hit can still use both.
- Fixed: Lunar Beam now waits for an enemy within 8 yards, so it is not dropped before the pack arrives.

### Feral · Mythic+ · v18.0.0
- Fixed: Barkskin and Survival Instincts no longer go out one right after the other at low health. They take turns to cover more time, and only stack at 30% health or less (new slider *Defensives - Stack Below HP*). A predicted big hit can still use both.

### Feral · Raid · v13.0.0
- Fixed: Berserk, Incarnation, Convoke the Spirits, trinkets and the combat potion are no longer used while you are out of melee range.
- Fixed: Barkskin and Survival Instincts no longer go out one right after the other at low health. They take turns to cover more time, and only stack at 30% health or less (new slider *Defensives - Stack Below HP*). A predicted big hit can still use both.

### Restoration · Mythic+ · v42.0.0
- New: on bosses, Ironbark goes on the tank just before a tank buster shown on the Encounter Timeline, even at full health. Turn off *Ironbark - Tank Buster* to keep it for low health only.

### Restoration · Raid · v33.0.0
- New: optional Ironbark just before a tank buster (*Ironbark - Tank Buster*). Off by default, because with two tanks the timeline does not say which one gets hit.
- Fixed: Ironbark no longer waits for the global cooldown.

### Guardian · Mythic+ · v15.0.0
- Fixed: Barkskin was used the moment you entered combat, and again every time it came off cooldown, even at full health. It is now kept for a predicted big hit or low health, following the Barkskin settings in *Survival*.

### Balance · Mythic+ · v20.1.0
- Changed: when you leave Bear Form on the move with an instant Starfire ready, that Starfire now takes you back to Moonkin Form through Fluid Form, so the global deals damage instead of going to the form.

## 2026-12-26

### Balance · Raid · v18.0.0
- Fixed: Barkskin waited for the global cooldown on a predicted hit or at low health. It now goes out instantly between casts, in the middle of a global if needed.

### Balance · Mythic+ · v20.0.0
- Fixed: Barkskin waited for the global cooldown on a predicted hit or at low health. It now goes out instantly between casts, in the middle of a global if needed.
- Changed: the default survival settings are now tuned for Mythic+ 20 and higher: Barkskin at 50% predicted health (was 40), Frenzied Regeneration 35% (was 30), healthstone 50% (was 40), health potion 35% (was 25), mid-cast emergency 45% (was 35) and the Heart of the Wild party heal 45% (was 35). Settings you already saved are kept, so reset them in the panel to get the new values.

### Feral · Mythic+ · v17.2.0
- Changed: the default survival settings are now tuned for Mythic+ 20 and higher: Barkskin at 60% health (was 50) and 50% predicted (was 40), Survival Instincts 45% (was 40), panic Bear Form 30% (was 25), healthstone 50% (was 40), health potion 35% (was 25) and the free Predatory Swiftness Regrowth in a group 50% (was 40). Settings you already saved are kept, so reset them in the panel to get the new values.

### Restoration · Mythic+ · v41.2.0
- Changed: the default survival settings are now tuned for Mythic+ 20 and higher: healthstone at 50% health (was 40), mid-cast emergency 45% (was 40) and Frenzied Regeneration 30% (was 25). Healing thresholds are the same: they already play well in a +20. Settings you already saved are kept, so reset them in the panel to get the new values.

### Devourer · Mythic+ · v1.2.0
- Changed: the default survival settings are now tuned for Mythic+ 20 and higher: Blur at 45% health (was 35) and 50% predicted (was 40), Darkness 35% (was 30), healthstone 50% (was 40) and health potion 35% (was 30). Settings you already saved are kept, so reset them in the panel to get the new values.

### Balance · Mythic+ · v19.2.0
- Changed: the settings panel is reorganized so related sliders sit together, in the same layout as Guardian: *Burst & Trinkets* and *Survival* come first, with a short note on how to tune the health thresholds. Names follow one pattern (spell, then what it changes). Defaults and in-game behavior are the same, and your saved settings are kept.

### Balance · Raid · v17.1.0
- Changed: the settings panel is reorganized so related sliders sit together, in the same layout as Guardian: *Burst & Trinkets* and *Survival* come first, with a short note on how to tune the health thresholds. Names follow one pattern (spell, then what it changes). Defaults and in-game behavior are the same, and your saved settings are kept.

### Devourer · Mythic+ · v1.1.0
- Changed: the settings panel is reorganized so related sliders sit together, in the same layout as Guardian: *Burst & Trinkets* and *Survival* come first, with a short note on how to tune the health thresholds. Names follow one pattern (spell, then what it changes). Defaults and in-game behavior are the same, and your saved settings are kept.

### Feral · Mythic+ · v17.1.0
- Changed: the settings panel is reorganized so related sliders sit together, in the same layout as Guardian: *Burst & Trinkets* and *Survival* come first, with a short note on how to tune the health thresholds. Names follow one pattern (spell, then what it changes). Defaults and in-game behavior are the same, and your saved settings are kept.

### Feral · Raid · v12.3.0
- Changed: the settings panel is reorganized so related sliders sit together, in the same layout as Guardian: *Burst & Trinkets* and *Survival* come first, with a short note on how to tune the health thresholds. Names follow one pattern (spell, then what it changes). Defaults and in-game behavior are the same, and your saved settings are kept.

### Restoration · Mythic+ · v41.1.0
- Changed: the settings panel is reorganized so related sliders sit together, in the same layout as Guardian: *Healing*, *Healing Cooldowns*, *Trinkets & Potion*, *Survival* and *Mana* come first, with a short note on how to tune the health thresholds. Names follow one pattern (spell, then what it changes). Defaults and in-game behavior are the same, and your saved settings are kept.

### Restoration · Raid · v32.1.0
- Changed: the settings panel is reorganized so related sliders sit together, in the same layout as Guardian: *Healing*, *Healing Cooldowns*, *Trinkets & Potion*, *Survival* and *Mana* come first, with a short note on how to tune the health thresholds. Names follow one pattern (spell, then what it changes). Defaults and in-game behavior are the same, and your saved settings are kept.

### Guardian · Mythic+ · v14.0.0
- Fixed: Barkskin and Survival Instincts waited for the global cooldown. They now go out instantly, in the middle of a global if needed.
- Fixed: Barkskin could stay locked while you were dying, because it was being saved for a tank buster or because the pack was almost dead. New *Barkskin - Emergency HP %* slider (45% by default): below it, Barkskin fires as soon as it is ready.
- New: *Incarnation - Min Pull Time Left* slider (25 seconds by default). Incarnation is no longer spent on a trash pull that is about to end. Bosses ignore it. Lunar Beam also skips trash with less than 8 seconds left.
- Changed: Incarnation no longer waits for the Heart of the Wild weave, about +1% to +1.5% damage at 3 to 5 targets in SimulationCraft and between -1% and +0.5% on a single target. It waits while you are still running with the pack, unless your health is low. The *Max Wait for Heart of the Wild* slider is gone.
- Changed: the settings panel is reorganized so related sliders sit together. Every health threshold, healthstone and health potion included, is in *Survival*, with a short note on how to tune it. Next come *Burst & Trinkets*, *Heart of the Wild* and *Rage*. Names follow one pattern (spell, then what it changes), with seconds marked. Your saved settings are kept.
- Changed: the default settings are now tuned for Mythic+ 20 and higher, where hits are bigger and packs live longer. Barkskin: 60% health (was 50) and 50% predicted (was 40). Survival Instincts: 50% health (was 40). Healthstone 50% (was 40), health potion 35% (was 25). The Heart of the Wild weave needs 85% health (was 80) and no tank buster within 8 seconds (was 6). Settings you already saved are kept, so reset them in the panel to get the new values.
- Changed: the recommended talents are now the most common build among the top-ranked Guardians doing +22 and higher (Moondust and The Light of Elune). The other popular variants sim within about 1% of it.

## 2026-12-24

### Balance · Raid · v17.0.0
- New: rebuilt for the Keeper of the Grove build (Celestial Alignment, Convoke the Spirits, Force of Nature, Sunseeker Mushroom). The talent string in the panel is updated.
- Changed: every burst now runs Force of Nature first, then Celestial Alignment on the next global, and Convoke the Spirits is cast inside the window while the treants' Harmony of the Grove is up.
- Changed: Wrath is the single target filler and Starfire is only used from three targets. Eclipse is cast whenever neither Eclipse is active, and Sunseeker Mushroom goes out under Solar Eclipse.
- Changed: Moonfire is no longer refreshed while the treants are out, since they apply it themselves.
- Removed: all Incarnation, Starweaver, Fury of Elune and Fluid Form logic, which this build no longer has. This build also drops Remove Corruption, so the self-cleanse options do nothing on it.

## 2026-12-23

### Guardian · Mythic+ · v13.0.0
- Fixed: Skull Bash was slow. It waited for the global cooldown and for Simia's spell queue, so a cast could finish before the interrupt went out. It now fires instantly on your target, mouseover and focus, the same as on Feral.

## 2026-12-19

### Guardian · Mythic+ · v12.2.0
- New: *Health Potion - Auto Use* switch. Turn it off and the rotation never drinks a health potion by itself. On by default, as before.
- Changed: the combat potion is no longer spent on a trash pack just because it is about to die. On trash it only goes out with Incarnation or Berserk; the "last 30 seconds" rule now applies to bosses only.
- Changed: the settings panel is reorganized. Potions, healthstone and trinkets now sit together at the top, Heart of the Wild has its own section, and taunt and pull options are grouped under *Threat & Pull*. *Auto Combat Potion* is now called *Combat Potion - Auto Use*, and *Auto Heart of the Wild* is *Heart of the Wild - Auto Use*. Your saved settings are kept.

### Feral · Mythic+ · v17.0.0
- New: the burst waits until you stop. With *Auto Burst* on, Tiger's Fury, your trinkets, the combat potion and Incarnation are held until you have stood still in melee for *Burst - Min Seconds Standing Still* (default 1 second). Keep moving to save the burst, stop to let it go. Once Incarnation is up nothing waits, and Tiger's Fury between bursts is not held. Set the slider to 0 to burst while moving, as before.
- Changed: with that slider on, trinkets and the combat potion go out at most 1 second before Incarnation instead of 5, so they are not spent if you start moving again.
- Removed: the rotation now supports only the recommended build. Convoke the Spirits, Wildstalker, Lunar Inspiration, Panther's Guile, Chomp and the plain Feral Frenzy are no longer handled, and the three Convoke settings are gone from the panel. Nothing changes on the recommended build.

### Feral · Mythic+ · v16.0.0
- Fixed: Ravage was often skipped. The rotation pressed it at the wrong moment, during the global cooldown, so the press failed and Shred took the global instead, leaving the Ravage proc and free Ferocious Bites sitting unused. Ravage now goes out like any other finisher.
- Changed: with *Auto Burst* on, Incarnation (or Berserk) now opens together with Tiger's Fury and your on-use trinket. If the trinket comes back within *Burst - Wait For Trinket* seconds (new slider, default 10), the burst and Tiger's Fury wait for it; a trinket further away is not waited for. Set the slider to 0 to never wait.
- Fixed: Tiger's Fury is no longer pressed on a flat 30-second cycle by its last-resort line, so it is ready when Incarnation comes back instead of sitting on cooldown.
- Changed: trinkets and the combat potion only go out in the seconds before the burst when Tiger's Fury will be ready for it too.

### Feral · Raid · v12.2.0
- Fixed: Ravage is now cast correctly on a Druid of the Claw build (it was pressed at the wrong moment and often skipped). The recommended raid build does not take Ravage, so nothing changes with it.

### Feral · Mythic+ · v15.3.0
- Changed: the *Burst Mode* dropdown is now an *Auto Burst* checkbox, the same as Balance. Turn it off to press Incarnation (or Berserk) yourself: as soon as the buff is up the rotation fires Tiger's Fury (if ready), both trinkets, the combat potion, Frantic Frenzy, the Prowl Rake and Convoke right away, with no fight-time checks. Incarnation no longer waits for Tiger's Fury.

### Feral · Mythic+ · v15.2.0
- New: *Burst Mode* option. On *Manual*, the rotation never opens Incarnation or Berserk by itself: press your Incarnation (or Berserk) key when the pull deserves it, such as a fresh pack, the boss or adds about to spawn. It waits up to 3 seconds for Tiger's Fury, and trinkets, the combat potion and Convoke follow inside the window. *Automatic* (the default) works as before.
- Changed: the recommended talent build now follows a top Mythic+ Feral: Druid of the Claw with Incarnation: Avatar of Ashamane, Ashamane's Guidance, Hunger for Battle, Moment of Clarity and Heart of the Wild. Copy the new string from the rotation panel.

## 2026-12-04

### Restoration · Mythic+ · v41.0.0
- Changed: the recommended talent build now follows a top player's +22 key (Innervate, Improved Ironbark, Passing Seasons, Thriving Vegetation, Wild Synthesis, Killer Instinct and Harmonious Constitution replace Stonebark, Overgrowth, Verdancy, Tranquil Mind, Astral Influence, Ursine Vigor and Bond with Nature). Copy the new string from the rotation panel.
- Changed: on packs, spare globals go to Starfire instead of refreshing damage-over-time effects: Sunfire is applied when missing and Moonfire is not maintained. Single target and movement work as before. More Starfire means more Dream of Cenarius healing.
- Changed: your own Germination is only refreshed while the group is short of lasting Rejuvenations, freeing globals for damage and healing others.
- Changed: out of combat, Symbiotic Relationship on the tank can be tried again after 1 second instead of 10.

## 2026-11-28

### Guardian · Mythic+ · v12.1.0
- Changed: Heartstop Poison (Murder Row) is now cleansed from you at 3 stacks instead of 4.

### Balance · Mythic+ · v19.1.0
- Changed: Heartstop Poison (Murder Row) is now cleansed from you at 3 stacks instead of 4.

### Balance · Raid · v16.1.0
- Changed: Heartstop Poison (Murder Row) is now cleansed from you at 3 stacks instead of 4.

### Feral · Mythic+ · v15.1.0
- Changed: Heartstop Poison (Murder Row) is now cleansed from you at 3 stacks instead of 4.

### Feral · Raid · v12.1.0
- Changed: Heartstop Poison (Murder Row) is now cleansed from you at 3 stacks instead of 4.

### Guardian · Mythic+ · v12.0.0
- Fixed: Heartstop Poison (Murder Row) was never cleansed from you. Simia's rule for it (wait for 4 stacks) only works when the rotation scans the group, so the self-only cleanse never saw it. It now has its own line and is removed from you at 4 stacks, same as a healer would.

### Balance · Mythic+ · v19.0.0
- Fixed: Heartstop Poison (Murder Row) was never cleansed from you. Simia's rule for it (wait for 4 stacks) only works when the rotation scans the group, so the self-only cleanse never saw it. It now has its own line and is removed from you at 4 stacks, same as a healer would.

### Balance · Raid · v16.0.0
- Fixed: Heartstop Poison (Murder Row) was never cleansed from you. Simia's rule for it (wait for 4 stacks) only works when the rotation scans the group, so the self-only cleanse never saw it. It now has its own line and is removed from you at 4 stacks, same as a healer would.

### Feral · Mythic+ · v15.0.0
- Fixed: Heartstop Poison (Murder Row) was never cleansed from you. Simia's rule for it (wait for 4 stacks) only works when the rotation scans the group, so the self-only cleanse never saw it. It now has its own line and is removed from you at 4 stacks, same as a healer would.

### Feral · Raid · v12.0.0
- Fixed: Heartstop Poison (Murder Row) was never cleansed from you. Simia's rule for it (wait for 4 stacks) only works when the rotation scans the group, so the self-only cleanse never saw it. It now has its own line and is removed from you at 4 stacks, same as a healer would.

### Guardian · Mythic+ · v11.0.0
- Fixed: Remove Corruption on yourself was picked but never pressed, because Simia has no @player keybind for it, and it held up the rest of the rotation for several seconds. It now goes through the spell's normal keybind, which the game puts on you while an enemy is targeted.
- Changed: Remove Corruption and the Devouring Rift affix cleanse are now cast only on yourself; the party is left to the healer. Skipped while you target a friendly player.

### Balance · Mythic+ · v18.0.0
- Changed: Remove Corruption is now cast only on yourself, through the spell's normal keybind (the game puts it on you while an enemy is targeted). The party is left to the healer. The same goes for the Devouring Rift affix cleanse. It is skipped while you target a friendly player, so it never lands on them.

### Balance · Raid · v15.0.0
- Changed: Remove Corruption is now cast only on yourself, through the spell's normal keybind (the game puts it on you while an enemy is targeted). The party is left to the healer. The same goes for the Devouring Rift affix cleanse. It is skipped while you target a friendly player, so it never lands on them.

### Feral · Mythic+ · v14.0.0
- Changed: Remove Corruption is now cast only on yourself, through the spell's normal keybind (the game puts it on you while an enemy is targeted). The party is left to the healer. The same goes for the Devouring Rift affix cleanse. It is skipped while you target a friendly player, so it never lands on them.

### Feral · Raid · v11.0.0
- Changed: Remove Corruption is now cast only on yourself, through the spell's normal keybind (the game puts it on you while an enemy is targeted). The party is left to the healer. The same goes for the Devouring Rift affix cleanse. It is skipped while you target a friendly player, so it never lands on them.

### Guardian · Mythic+ · v10.0.0
- Fixed: corpse looting now waits until you are out of combat or no enemy is within 10 yards. Before, it could fire mid-pull and hold up dispels, Soothe and the rest of the utility below it.
- Changed: Remove Corruption now follows the same rule as the healer. Heartstop Poison (Murder Row) waits for 4 stacks instead of being cleansed at 2, and the regular dispel and the Devouring Rift cleanse now include you along with the party.

### Balance · Mythic+ · v17.0.0
- Fixed: corpse looting now waits until you are out of combat or no enemy is within 10 yards. Before, it could fire mid-pull and hold up dispels, Soothe and the rest of the utility below it.

### Balance · Raid · v14.0.0
- Fixed: corpse looting now waits until you are out of combat or no enemy is within 10 yards. Before, it could fire mid-pull and hold up dispels, Soothe and the rest of the utility below it.

### Feral · Mythic+ · v13.0.0
- Fixed: corpse looting now waits until you are out of combat or no enemy is within 10 yards. Before, it could fire mid-pull and hold up dispels, Soothe and the rest of the utility below it.

### Feral · Raid · v10.0.0
- Fixed: corpse looting now waits until you are out of combat or no enemy is within 10 yards. Before, it could fire mid-pull and hold up dispels, Soothe and the rest of the utility below it.

### Restoration · Raid · v32.0.0
- Fixed: corpse looting now waits until you are out of combat or no enemy is within 10 yards. Before, it could fire mid-pull and hold up dispels, Soothe and the rest of the utility below it.

## 2026-11-14

### Guardian · Mythic+ · v9.0.0
- Fixed: Ironfur now goes out off the global cooldown, as intended. The off-GCD marker it used is ignored by Simia, so every Ironfur waited for the global and took the slot of a Mangle, Thrash or Moonfire.

### Guardian · Mythic+ · v8.1.0
- Internal: uses the current Simia name for "this party member is you". No change in behavior.

### Restoration · Mythic+ · v40.1.0
- Internal: uses the current Simia name for "this party member is you". No change in behavior.

### Restoration · Raid · v31.1.0
- Internal: uses the current Simia name for "this party member is you". No change in behavior.

## 2026-11-11

### Restoration · Mythic+ · v40.0.0
- Mark of the Wild in combat now only counts living allies in range. With someone dead in the group it used to recast every 15 seconds, spending a healing global each time, until the battle res.

### Restoration · Raid · v31.0.0
- Mark of the Wild in combat now only counts living allies in range. With someone dead in the group it used to recast every 15 seconds, spending a healing global each time, until the battle res.

## 2026-11-05

### Guardian · Mythic+ · v8.0.0
- Mark of the Wild is now also recast in combat when you or a living ally in range is missing it (after a battle res, for example). Only when it is safe to leave Bear Form for a moment: above the Heart of the Wild health threshold, no heavy hit or tank buster coming, and not during Incarnation or Berserk.

### Feral · Mythic+ · v12.1.0
- If Swipe cannot be cast in AoE (blocked in Simia, or the target is out of its reach), the rotation now Shreds instead of suggesting nothing.

### Feral · Raid · v9.1.0
- If Swipe cannot be cast in AoE (blocked in Simia, or the target is out of its reach), the rotation now Shreds instead of suggesting nothing.

## 2026-11-01

### Feral · Mythic+ · v12.0.0
- New recommended talents: the Mythic+ build of the world's top Feral, Tigerccat (Convoke the Spirits and Berserk, with Merciless Claws). Copy the new string from the rotation panel.
- Night Elves: Shadowmeld is now spent on a stealth Rake inside Berserk or Incarnation, as the top Ferals play it (+0.3% to +1% damage in SimulationCraft). New *Shadowmeld - Stealth Rake* option to turn it off.
- Auto-attack is no longer restarted while you are stealthed. It broke the stealth before the Rake landed.
- Fixed: the rotation read the Berserk / Incarnation cooldown as always ready. Trinkets and the combat potion went out on cooldown instead of in the burst window, and Tiger's Fury never lined up with the next burst. Trinkets now wait for the window again, as *Trinkets - Only In Burst* says (up to about 1% damage in SimulationCraft dungeon sims).
- On the Incarnation build, Incarnation, trinkets and the potion no longer wait for you to stand still: being in melee range is enough. Strafing on a boss used to hold Incarnation about 5 seconds and a trinket over 8. The Convoke build is unchanged: its window still waits for you to stand still, so Berserk and the Convoke channel go out together.
- With Incarnation, the one Prowl it allows in combat is now spent on a stealth Rake, once per window and without clipping a stealth opener Rake (up to +0.5% damage in SimulationCraft).
- During Incarnation, Ferocious Bite no longer waits for more energy than it can spend, so finishers go out sooner (+0.2% to +0.5%).
- Tiger's Fury is no longer held back for Frantic Frenzy on packs. In dungeon sims that hold cost about 0.6%.
- Panic Bear no longer flips between Bear and Cat on a build without Heart of the Wild.
- Mark of the Wild is now also recast in combat when you or a living ally in range is missing it (after a battle res, for example). Never during Berserk or Incarnation, and never while stealthed.
- Settings: trinkets and potion have their own *Trinkets & Potion* section, and the Convoke-only options say so.

### Feral · Raid · v9.0.0
- Fixed: the rotation read the Berserk cooldown as always ready, so trinkets and the combat potion went out on cooldown instead of in the Berserk window. They wait for the window again.
- The hold that lines Berserk up with Convoke now reads the real cooldown (before, it could not work). Not yet checked in game.
- Auto-attack is no longer restarted while you are in Prowl or Shadowmeld, which broke the stealth before your Rake.
- Mark of the Wild is now also recast in combat when you or a living ally in range is missing it (after a battle res, for example). Never during Berserk, and never while stealthed.

## 2026-10-30

### Balance · Mythic+ · v16.0.0
- Mark of the Wild is recast when anyone in the group is missing it, not only when you are. Before, if you already had the buff, a party member who died, joined late or was out of range stayed without it.

### Balance · Raid · v13.0.0
- Mark of the Wild is recast when anyone in the group is missing it, not only when you are. Before, if you already had the buff, a party member who died, joined late or was out of range stayed without it.

### Feral · Mythic+ · v11.0.0
- Mark of the Wild is recast when anyone in the group is missing it, not only when you are. Before, if you already had the buff, a party member who died, joined late or was out of range stayed without it.

### Feral · Raid · v8.0.0
- Mark of the Wild is recast when anyone in the group is missing it, not only when you are. Before, if you already had the buff, a party member who died, joined late or was out of range stayed without it.

### Guardian · Mythic+ · v7.0.0
- Mark of the Wild is recast when anyone in the group is missing it, not only when you are. Before, if you already had the buff, a party member who died, joined late or was out of range stayed without it.

### Restoration · Mythic+ · v39.0.0
- Mark of the Wild is recast when anyone in the group is missing it, not only when you are. Before, if you already had the buff, a party member who died, joined late or was out of range stayed without it.

### Restoration · Raid · v30.0.0
- Mark of the Wild is recast when anyone in the group is missing it, not only when you are. Before, if you already had the buff, a party member who died, joined late or was out of range stayed without it.

## 2026-10-29

### Restoration · Mythic+ · v38.0.0
- Soulcoiler Ritual Vessel goes out much earlier: off the global cooldown (even mid-cast), up to 8 seconds before an enemy AoE lands instead of 3, and as soon as the group starts dropping. Its 2-second summon used to land the barriers after the hit.
- The emergency cast cut was removed: a hardcast is no longer interrupted at low health.

### Restoration · Raid · v29.0.0
- Soulcoiler Ritual Vessel goes out much earlier: off the global cooldown (even mid-cast), up to 8 seconds before an enemy AoE lands instead of 3, and as soon as the group starts dropping. Its 2-second summon used to land the barriers after the hit.

### Guardian · Mythic+ · v6.0.0
- New recommended talents: the Mythic+ build of the world's top Guardian. Copy the new string from the rotation panel.
- Rage goes into Ironfur from 40 rage instead of only near the cap. Rage no longer sits at 100 (about 10% of it was being wasted), you keep more Ironfur stacks, and Mangle is no longer held back by a full rage bar.
- Dream Conduit procs are now spent on Maul. That Maul awakens a guardian spirit: Thrash and Mangle reset and hit 30% harder. Before, most of those procs expired unused.
- Wild Guardian goes out right after Incarnation instead of waiting for Lunar Beam, so its bonus covers the whole window.
- Frenzied Regeneration fires below 85% effective health (was 75%): in 12.1 it costs only 10 rage.
- In AoE below 3 targets, Moonfire replaces Swipe as the filler.

## 2026-10-28

### Restoration · Mythic+ · v37.1.0
- New defaults, taken from the author's own tuned settings:
  - *Mouseover Emergency HP % (effective)*: 75 → 60
  - *Regrowth Emergency HP % (real HP)*: 60 → 35
  - *Regrowth HP % (effective)*: 90 → 83
  - *Nature's Swiftness HP % (effective)*: 70 → 65
  - *Innervate Mana %*: 75 → 70
  - *DPS - Group HP % (effective)*: 85 → 80
  - *Barkskin - Predicted HP % Remaining (effective)*: 50 → 60

### Balance · Mythic+ · v15.0.0
- Moonfire and Sunfire on your mouseover now work while moving and during the burst opener, not only while standing still in AoE. *Spread DoTs on Mouseover* behaves as described again.

### Balance · Raid · v12.0.0
- Moonfire and Sunfire on your mouseover now work while moving and during the burst opener, not only while standing still in AoE. *Spread DoTs on Mouseover* behaves as described again.

## 2026-10-27

### Restoration · Mythic+ · v37.0.0
- Soulcoiler Ritual Vessel is now used as the group defensive it is: its five barriers (-50% damage taken) go out about 3 seconds before an enemy AoE lands, or when the group is already taking heavy damage, instead of waiting for Convoke. Your other trinkets are unchanged.

### Restoration · Raid · v28.0.0
- Soulcoiler Ritual Vessel is now used as the group defensive it is: its five barriers (-50% damage taken) go out about 3 seconds before an enemy AoE lands, or when the group is already taking heavy damage, instead of waiting for Convoke. Your other trinkets are unchanged.

## 2026-10-25

### Guardian · Mythic+ · v5.1.0
- Heartstop Poison (Murder Row) is now dispelled from 2 stacks instead of 4, on you and on the party. Dispelling yourself with it is covered by its own line.

## 2026-10-24

### Restoration · Mythic+ · v36.0.0
- New recommended talents: the Mythic+ build of the world's top Restoration Druid, with Dream of Cenarius, Verdancy, Stonebark, Tranquil Mind and Astral Influence. Copy the new string from the rotation panel.
- Damage now works like his: Sunfire and Moonfire kept up, then Starfire on packs and Wrath on a single target, which heal through Dream of Cenarius. Starsurge only while moving. Heart of the Wild is off by default.
- Wild Growth goes out much more often: keeping Abundance up no longer comes before Wild Growth or the emergency Regrowth.
- Swiftmend prefers allies with Regrowth or Wild Growth, so it stops eating Rejuvenations.
- Convoke needs 2 injured allies instead of 3, and its default health line is 85% instead of 75%, so it comes back about once a minute.
- Barkskin goes out a little earlier by default (50%): Flower Walk heals the group around you while it is up.
- Ironbark defaults to *All Members* (a healing cooldown with Stonebark), and *Tanks Only* never lands on you.

### Restoration · Raid · v27.0.0
- Free globals now go to a Rejuvenation blanket on raid members who do not have one, before any damage spell. New sliders: *Rejuvenation Blanket - Max Active* (default 10) and *Min Mana %* (default 25). The old cap stopped spreading Rejuvenation after 5, a number made for a 5-player party.
- Swiftmend goes on yourself first. It eats the free Regrowth copy that Rampant Growth puts on your Lifebloom target, instead of eating an injured raider's Rejuvenation or Wild Growth. Soul of the Forest, Tree of Life stacks, Everbloom's bloom burst and Symbiotic Bloom still trigger.
- Wild Growth goes out much closer to its cooldown: it now comes before Lifebloom upkeep and Abundance Regrowth, and its default health line is 95%.
- Ironbark set to *Tanks Only* never lands on you.
- Convoke's default health line is 75%, so it no longer sits ready for half a minute.

### Balance · Mythic+ · v14.0.0
- Remove Corruption now follows Simia's standard dispel: it cleanses the poisons and curses on Simia's dispel list from anyone in the party, you included, with no setting to turn on.
- The "Remove Corruption - Self" and "Remove Corruption - Party" options were removed.

### Balance · Raid · v11.0.0
- New recommended talents: a build with Starweaver, Meteorites, Meteor Storm, Radiant Moonlight and Lunation (still Elune's Chosen). Copy the new string from the rotation panel.
- Starweaver is now used: a free Starfall is cast as soon as it procs, and so is a free Starsurge. Before, those free casts expired unused. Worth about +4.5% damage on a single target and +5.5% on 3 targets in SimulationCraft on the new build.
- Also works while moving and in the opener.
- Starsurge in Eclipse now goes out from 40 Astral Power instead of 50 (+0.4% on a single target).
- Measured against the previous build on the same SimulationCraft: the new build is about +16% with 2 targets and +12% with 3, and 2% behind on pure single target. The previous build's string is in the Balance Raid guide for single-target-only fights.

### Balance · Raid · v10.0.0
- Remove Corruption now follows Simia's standard dispel: it cleanses the poisons and curses on Simia's dispel list from anyone in the party, you included, with no setting to turn on.
- The "Remove Corruption - Self" and "Remove Corruption - Party" options were removed.

### Feral · Mythic+ · v10.0.0
- Remove Corruption now follows Simia's standard dispel: it cleanses the poisons and curses on Simia's dispel list from anyone in the party, you included, with no setting to turn on.
- The "Remove Corruption - Self" and "Remove Corruption - Party" options were removed.

### Feral · Raid · v7.0.0
- Remove Corruption now follows Simia's standard dispel: it cleanses the poisons and curses on Simia's dispel list from anyone in the party, you included, with no setting to turn on.
- The "Remove Corruption - Self" and "Remove Corruption - Party" options were removed.

### Guardian · Mythic+ · v5.0.0
- Remove Corruption now follows Simia's standard dispel: it cleanses the poisons and curses on Simia's dispel list from anyone in the party, you included, with no setting to turn on.
- The "Remove Corruption - Self" and "Remove Corruption - Party" options were removed.

## 2026-10-23

### Devourer · Mythic+ · v1.0.0
- New rotation: Devourer Demon Hunter for Mythic+, on the meta Annihilator build.
- Follows the current SimulationCraft priority: Void Metamorphosis as soon as it is ready, Collapsing Star and Void Ray inside it, Reap only on a full load of souls, Voidfall spent at 3 stacks.
- Never cuts the Void Ray channel or the Collapsing Star cast, and never starts either while moving.
- Predictive Blur, Darkness and Soul Immolation for defense; Disrupt on target, mouseover and focus; Consume Magic purge.

### Restoration · Mythic+ · v35.0.0
- Temple of Sethraliss, last boss: hover or target the Avatar of Sethraliss once and the rotation sets it as your focus. From then on every heal goes to the Avatar while it is friendly, with no need to keep the mouse on it.
- On the Avatar it uses Nature's Swiftness with an instant Regrowth, Wild Growth, Rejuvenation, Germination, Swiftmend and Regrowth.
- The party is not forgotten: if anyone drops below the new "Party Safety HP %" slider (default 50%), the rotation goes back to healing the party, cooldowns included, until they are safe.
- No heals are wasted while Defiling Taint blocks healing on the Avatar.

### Restoration · Mythic+ · v34.0.0
- The combat potion is pressed once, and nothing else is pressed for 0.4s after it, so it no longer lands on top of the Convoke channel.
- Healthstone and health potion are never used during Convoke or Tranquility. Barkskin is never used during Tranquility, whose channel breaks on any action; it still fires during Convoke.

### Restoration · Mythic+ · v33.0.0
- The combat potion now goes out before Convoke. Convoke waits for it while it is available.

### Restoration · Mythic+ · v32.0.0
- Convoke is only cast from caster form. Cat Form was missing from the check, so Convoke could go out with Feral spells.
- "Shift Out For Convoke" now also leaves Cat Form.
- A Convoke you queue by hand waits until you are out of Bear, Cat and Moonkin.

### Restoration · Mythic+ · v31.0.0
- Symbiotic Relationship is no longer cast twice on the tank.

### Restoration · Raid · v26.0.0
- The combat potion is pressed once, and nothing else is pressed for 0.4s after it, so it no longer lands on top of the Convoke channel.
- Healthstone and health potion are never used during Convoke or Tranquility. Barkskin is never used during Tranquility.

### Restoration · Raid · v25.0.0
- The combat potion now goes out before Convoke. Convoke waits for it while it is available.

### Restoration · Raid · v24.0.0
- Convoke is only cast from caster form, and "Shift Out For Convoke" leaves any animal form.
- A Convoke you queue by hand waits until you are out of Bear, Cat and Moonkin.

### Guardian · Mythic+ · v4.0.0
- Incarnation is no longer held back indefinitely while Heart of the Wild is ready. It waits through the HotW delay at the pull plus a few seconds (new "Max Wait" slider), then goes.
- Mark of the Wild is only cast out of combat.
- "Pull with Mouseover Moonfire" is now off by default.
- Ironfur is spent on Gory Fur procs, and Wild Guardian is not recast while its spirit is active.
- Mangle's rage threshold with Soul of the Forest is fixed.
- Settings panel reorganized into clear sections, with descriptions on every option.

### Balance · Mythic+ · v13.0.0
- Barkskin, Panic Bear, interrupts and dispels now work without a valid target, for example while a boss is untargetable.
- The emergency cast cut no longer loops: it only cuts a cast when Panic Bear is about to fire.
- Incarnation follows Fury of Elune even if you start moving, and is also used from the movement list.
- Touch the Cosmos procs go to Starsurge on single target instead of Starfall.
- The burst waits for Moonfire on the whole pack again (capped at 10 targets).
- Mark of the Wild only out of combat. Root breaking waits for your cast to finish.
- With Fluid Form, moving puts you back in Moonkin Form directly.
- Settings panel reorganized; the unused "Auto Combat" option was removed.

### Balance · Raid · v9.0.0
- Barkskin, Panic Bear, interrupts and dispels now work without a valid target.
- You no longer get stuck in Bear Form after a root break at low health.
- The emergency cast cut only fires when Panic Bear is about to follow. Frenzied Regeneration is not recast over itself.
- The opener now triggers on Incarnation charges, so the single-target priority runs between bursts.
- Touch the Cosmos procs and Astral Power go to Starsurge on single target, opener included.
- Starlord, Atmospheric Exposure and the Heart of the Wild bear morph are now detected reliably.
- Unused talent lines from the old Grove build removed. Settings panel reorganized.

### Feral · Mythic+ · v9.0.0
- Root breaking never cuts Convoke.
- Panic Bear no longer flips between Bear and Cat while your health is low.
- Predatory Swiftness, Apex Predator's Craving, Clearcasting and Sudden Ambush procs are detected reliably.
- Tiger's Fury no longer waits for a Berserk that is being held for Convoke.
- Mark of the Wild only out of combat. Predictive Barkskin accounts for your active defensives.
- Settings panel reorganized, with a Self Healing section for the Regrowth options.

### Feral · Raid · v6.0.0
- Root breaking never cuts Convoke.
- Predatory Swiftness, Apex Predator's Craving, Clearcasting and Sudden Ambush procs are detected reliably.
- Mark of the Wild only out of combat. Predictive Barkskin accounts for your active defensives.
- Settings panel reorganized, with a Self Healing section for the Regrowth options.

## 2026-10-22

### Restoration · Mythic+ · v30.1.0
- Settings panel reorganized into clear sections, with descriptions on every option. No change in behavior.

### Restoration · Mythic+ · v30.0.0
- Emergency cast cut never interrupts Tranquility or Convoke.
- Emergency defensives and the emergency Regrowth read your real health.
- Heals pick the lowest health percentage first.
- Rejuvenation spreading respects Abundance, and Swiftmend is used on cooldown.

### Restoration · Raid · v23.0.0
- Tree of Life from Reforestation is now detected: Wild Growth and instant Regrowth during it, and nothing shifts you out of it.
- New option: build 3 Reforestation stacks out of combat, so the first Swiftmend of a trash pull turns you into a tree.
- Cooldown order like Mythic+: Nature's Swiftness then an instant Regrowth, trinkets and potion with Convoke.
- Barkskin, healthstone and health potion also work outside of casts. New Regrowth Emergency slider.
- Convoke is no longer attempted while moving. Mark of the Wild is cast out of combat first.

Earlier history lives in the git log.
