# GuardianElune — rationale
Every technical comment that used to live in `FerrazGuardianElune.yaml`, moved out so the
rotation file can stay readable. Nothing here was rewritten: the text is
verbatim, in file order. The YAML keeps a short comment at each of these
points.

Read this before changing the matching line — most of it records something
that was already tried and failed.

## Standing priority: survival first, damage second

Ferraz's own framing (2026-09-13). This is a **tank** rotation. When a choice
here trades DPS against staying alive - or against not throwing a cooldown
away on bad timing - survival wins, even against a measured sim number.

This already explains decisions elsewhere in this file that look like they
leave DPS on the table:
- `potion_sync_burst` locked to always-sync despite measuring +1.89% worse
  unsynced in DungeonSlice (see the entry below) - consistency with the
  Incarnation window mattered more than the isolated potion number.
- Every defensive gate (Barkskin, Survival Instincts, Frenzied Regeneration)
  is predictive-first, reactive second, and explicitly **unvalidated by
  simulation** - SimC cannot model incoming raid damage, so none of it can be
  tuned against a profileset at all. It is tuned against staying up.
- The HotW weave's forward-looking gates (`hotw_buster_window`,
  `hotw_hp_pct`, `hotw_min_ttd`) exist to stop the weave from dropping Bear
  Form's armour and stamina right as a hit lands - a DPS cooldown that is
  allowed to cost survivability if timed wrong is not a DPS win.

When a future change is tempting because a sim shows more DPS, check first
whether it costs anything on the survival side before taking it. A number
that only improves damage is not automatically the right call here.

---

## version: "1.8.0"

`FerrazGuardianElune.yaml` line 1

```
=============================================================================
Guardian Druid — spec 104 — patch 12.1 (Midnight) — Elune's Chosen, M+.
=============================================================================

LISTS
  main            plumbing, form, survival, utility, delegates damage.
  set_tank_var    reads the Encounter Timeline into 2 variables.
  defensives      Barkskin / Survival Instincts / Frenzied Regen.
  cooldowns       Lunar Beam, Berserk/Incarnation, racials.
  bear            form + rage spending, shared, runs before st/aoe.
  st / aoe        damage priority, <2 / 2+ enemies (var.aoe_mode).

ST: Moonfire uptime -> Thrash (Lunar Calling) -> Thrash to stacks -> Mangle
-> Moonfire (Galactic Guardian) -> Thrash on CD -> Moonfire (Lunation) ->
Swipe filler. AoE: same but both Thrash lines promoted above Moonfire, no
Lunation slot.

Measured with SimC 1210-01, fight_style=DungeonSlice, against this
character's actual gear/talents. Harness sim/ab_test.py, target_error=0.15
(~±0.08%) — under ~0.2% is noise and not quoted. NOT validated: everything
defensive (no M+ damage-intake model) — defensives list, tank-buster
prediction, var.heavy_incoming, all Defensive HP/Prediction sliders.

Untalented on this character (harmless dead lines, flagged inline): Red
Moon, Convoke the Spirits, Sundering Roar, Ravage, Bristling Fur, Fluid
Form, Moonkin Form, Wildpower Surge, Killing Blow, Fount of Strength, the
Rake/Rip/Shred/Ferocious Bite catweave.

Numeric spell IDs (name is ambiguous): 77758 Thrash(Bear) vs 106832
Thrash(Cat); 213764 Swipe(Bear) vs 106785 Swipe(Cat); 1261868 HotW in Cat
Form (button morphs); 1307881 Gory Fur (3 spells share the display name).
=============================================================================
```

---

## spell_overrides:

`FerrazGuardianElune.yaml` line 47

```
=============================================================================
SPELL OVERRIDES — AND-ed into every occurrence of that spell in the file.
=============================================================================
```

---

## incarnation_guardian_of_ursoc: "!buff.incarnation_guardian_of_ursoc.up"

`FerrazGuardianElune.yaml` line 51

```
Maul and Mangle deliberately NOT overridden globally: an old Mangle
override (Gore+low rage+Thrash-on-CD+<=3 enemies, all at once) cut it
from ~78 to ~15 casts/fight — removing it measured +1.5% ST, +4.9% at 5.
Per-line conditions in bear/st/aoe do the real gating now.

Blocks re-suggesting Incarnation while its own buff is up.
```

---

## moonfire: "!talent.lunar_calling.enabled|cooldown.77758.down|enemies.combat.8y=0"

`FerrazGuardianElune.yaml` line 59

```
Lunar Calling makes Thrash cast Moonfire — only allow raw Moonfire when
untalented, Thrash is on CD, or nothing is in Thrash range.
```

---

## barkskin: "(!player.inmythicplus|fight_remains>=20|player.on_last_boss)&(variable.tank_buster_remains<=1|variable.tank_buster_casting|variable.tank_buster_remains>34)"

`FerrazGuardianElune.yaml` line 63

```
Barkskin held for a predicted tank buster (Encounter Timeline, see
set_tank_var) unless the fight is short/final enough that holding is pointless.
```

---

## config:

`FerrazGuardianElune.yaml` line 67

```
=============================================================================
CONFIG — defensive defaults are unvalidated by simulation.
=============================================================================
```

---

## about:

`FerrazGuardianElune.yaml` line 71

```
Display-only build stamp — keep in sync with version:/patch: above.
```

---

## recommended_talents:

`FerrazGuardianElune.yaml` line 78

```
Exact string every number here was measured against (sim/Tassiana_guardian.simc).
```

---

## survival_instincts_hp_pct:

`FerrazGuardianElune.yaml` line 85

```
=== DEFENSIVE HP THRESHOLDS === (reactive: fire once HP already dropped)
```

---

## survival_instincts_dmg_pct:

`FerrazGuardianElune.yaml` line 108

```
=== PREDICTED INCOMING DAMAGE THRESHOLDS ===
Proactive. incoming.mitigated.pct is post-defensives, so NOT comparable
to the HP sliders above (40 here != 40 there).
```

---

## ironfur_dmg_pct:

`FerrazGuardianElune.yaml` line 125

```
Drives var.heavy_incoming: above this, rage goes to Ironfur not Raze/Maul.
```

---

## rage_deficit_maul:

`FerrazGuardianElune.yaml` line 134

```
=== RAGE SPENDING === (100 cap on this build — default 20 fires at 80+ rage)
```

---

## auto_hotw:

`FerrazGuardianElune.yaml` line 143

```
=== COOLDOWN CONFIGURATIONS ===
HotW weave is the single most valuable thing here (-15% DungeonSlice if
removed). These 3 sliders gate it — loosening all three measured -3.3%.
```

---

## use_potion:

`FerrazGuardianElune.yaml` line 168

```
Combat potion. The file carried NO potion line at all before 1.1, which is
why every variant below beats the old baseline by so much.
```

---

## potion_sync_burst:

`FerrazGuardianElune.yaml` line 177

```
Measured on DungeonSlice against this file's own priority:
    sync with Incarnation/Berserk   +3.45%
    fire as soon as it is ready     +5.34%
    sync, but not if Berserk >30s   +3.27%   (no better than plain sync)
Syncing loses because the burst itself is deliberately held for the HotW
weave (see the berserk/incarnation lines in `cooldowns`), so "wait for
Incarnation" leaves the potion unused through that whole window.
```

---

## lunar_beam_moving_check:

`FerrazGuardianElune.yaml` line 191

```
Lunar Beam plants a ground effect; casting it while running wastes it.
```

---

## MO_moonfire:

`FerrazGuardianElune.yaml` line 197

```
=== MOUSEOVER CONFIGURATIONS ===
```

---

## engine_loot_nearby:

`FerrazGuardianElune.yaml` line 207

```
=============================================================================
VARIABLES
=============================================================================
=== ENGINE & DISPEL CONFIGURATIONS ===
Inlined from Simia's _shared.yaml instead of inherited, so every piece has
a toggle. See the `engine` list for what was left out and why.
Druid removes POISON and CURSE only (remove_corruption 2782) plus enrage
offensively (soothe 2908) — simia_data_dump/_dispeldata.yaml. The .list
suffix applies Simia's own dispel_list filter.
UNVALIDATED: SimC models none of this.
```

---

## aoe_mode: enemies.combat.8y>=2&state.aoe

`FerrazGuardianElune.yaml` line 299

```
2+ enemies (threshold: 2 measured +0.70%, 4 measured -0.79% vs 3), and the
user's AoE toggle.
```

---

## heavy_incoming: incoming.mitigated.pct>=config.ironfur_dmg_pct

`FerrazGuardianElune.yaml` line 303

```
Big hit predicted -> routes rage to Ironfur over Raze/Maul. Unmeasured:
SimC has no equivalent prediction, treats this as permanently false.
```

---

## hotw_weave: config.auto_hotw&talent.heart_of_the_wild&cooldown_bypass.heart_of_the_wild.ready&target.valid&target.attackable&player.combat&combat.time>=config.hotw_delay&health.pct>=config.hotw_hp_pct&buff.ironfur.up&!buff.incarnation_guardian_of_ursoc.up&!buff.berserk.up

`FerrazGuardianElune.yaml` line 307

```
Gate for the HotW weave: feature on, talented, ready, live target,
combat running long enough, HP above floor, Ironfur already up, no
burst window active (burst and weave compete for the same GCDs).
```

---

## engine:

`FerrazGuardianElune.yaml` line 313

```
Everything spell_queue / sanity_checks / auto_target / auto_heal used to do,
inlined so each piece is configurable. `sanity_checks` is not just guards —
it also calls auto_dispel, affix, auto_purge_enrage, auto_brez, auto_rez and
auto_combat_potion, and that last one fought this file's own combat_potion
line. The five return guards are copied verbatim; dropping any of them lets
the rotation fire while dead or mounted.
Not copied (no Druid content): anti_cc, auto_freedom, auto_feign_death,
auto_death_grip, auto_combat_potion.
```

---

## - queue_spell,if=!player.casting&!player.channeling

`FerrazGuardianElune.yaml` line 322

```
`&`, not `|`. With `|` the condition is true whenever you are not doing at
least ONE of the two things — and you are almost never casting AND
channelling at once, so it read true on essentially every pass. The queue
is meant to flush only when you are genuinely free.
```

---

## - attack_target,off_gcd=true,delay=100,if=player.combat&target.exists&target.attackable&target.alive&target.in_melee&!player.auto_attacking

`FerrazGuardianElune.yaml` line 337

```
Melee-only, and this file IS melee: keeps auto-attack running.
target.in_melee, not target.range<=8: SIMIA_DOCUMENTATION rule 7 — range is
EDGE distance, so 'max melee' reads 4.5 on a small mob and 2.33 on a
9-reach boss. The shared list used the constant; this does not.
```

---

## - soothe.mouseover,name="Soothe Enrage (Mouseover)",range_check=mouseover,if=config.soothe_mouseover&mouseover.exists&mouseover.enemy&mouseover.attackable&!mouseover.dead&mouseover.combat&mouseover.purgeable.enrage

`FerrazGuardianElune.yaml` line 346

```
Hovering is the only way to Soothe a mob you are not targeting — see
the soothe_mouseover config for why a search line is impossible.
```

---

## - target_enemy,delay=200,off_gcd=true,if=config.engine_auto_target.has(0)&!target.exists&enemies.combat.8y>=1

`FerrazGuardianElune.yaml` line 358

```
Melee auto target: 8y, matching the shared melee list.
```

---

## - target_enemy,name="Swap Off Storm Blessed",delay=500,off_gcd=true,if=target.buff.1289229.up&enemies.combat.40y>=2

`FerrazGuardianElune.yaml` line 363

```
--- Temple of Sethraliss, Adderis and Aspix ---------------------------
Storm Blessed alternates between the two bosses and gives its holder
"Immunity - Damage Only" on every school — a hard immunity, not a
reduction. Damage into it is wasted entirely, so swap off.

1289229 is the AURA. 1310311 is the 2.5s cast that applies it; checking
the cast id would only ever be true for those 2.5 seconds. Same trap as
Symbiotic Relationship, where the cast and the aura are different ids.

target_enemy takes no filter — it is "target nearest enemy" and CYCLES
on repeated presses, like Tab. So the pattern is to describe why the
CURRENT target is wrong and let it re-evaluate next pass; delay=500
keeps that from spinning. This is the same shape the official rotations
use for interrupt scanning.

enemies.combat.40y>=2 stops it hunting once one boss is dead: the
survivor gains Frenzy (1292035), never Storm Blessed, and with nothing
to swap to the line would otherwise cycle for nothing. 40y in every
file, melee included — the count only asks "is there another boss",
not "is it in melee range".

No config toggle: the condition is one boss aura in one dungeon, and
there is no reason to ever want to keep hitting an immune target.
```

---

## set_tank_var:

`FerrazGuardianElune.yaml` line 388

```
Tank-buster prediction feeding the barkskin override. Reads the native
Encounter Timeline (C_EncounterTimeline, 12.0+) instead of hardcoded boss
ability names.
```

---

## defensives:

`FerrazGuardianElune.yaml` line 396

```
Predicted damage first, reactive HP second. Unvalidated by simulation.
```

---

## - lunar_beam,if=target.valid&(!config.lunar_beam_moving_check|player.moving.time<=1)

`FerrazGuardianElune.yaml` line 406

```
Deliberately unsynced from Incarnation/Berserk — forcing sync measured
+0.17% (noise). Moving check: it's a ground effect, running out wastes it.
```

---

## - berserk,if=target.valid&(!config.auto_hotw|!talent.heart_of_the_wild|!cooldown_bypass.heart_of_the_wild.ready)

`FerrazGuardianElune.yaml` line 410

```
Berserk/Incarnation are mutually exclusive talents, both listed so the
file works either way. Held until HotW is spent — delaying burst for the
weave measured +0.95% DungeonSlice (-10.6% Patchwerk, M+-specific).
First two clauses are the escape hatch when there's no weave to wait for.
```

---

## - combat_potion,name="Combat Potion",if=config.use_potion&combat_potion.ready&player.combat&(!config.potion_sync_burst|buff.incarnation_guardian_of_ursoc.up|buff.berserk.up|fight_remains<=30)

`FerrazGuardianElune.yaml` line 417

```
Combat potion. With potion_sync_burst ON it rides the Incarnation/Berserk
buff; OFF, the first clause is always true and it fires on cooldown.
fight_remains<=30 stops a potion being carried unused to the end.
```

---

## - blood_fury

`FerrazGuardianElune.yaml` line 424

```
Racials, unconditional — dead on a Harronir character, kept for race changes.
```

---

## bear:

`FerrazGuardianElune.yaml` line 430

```
Form + rage spending, shared by st/aoe. Called BEFORE them in main, so
anything here outranks the whole damage priority.
```

---

## - ironfur,use_off_gcd=1,name="Ironfur (uptime)",if=buff.ironfur.remains<2&player.combat

`FerrazGuardianElune.yaml` line 435

```
--- Ironfur, off the global cooldown (use_off_gcd=1, neutral for damage
but correct for M+ — not losing a GCD to armour) ---
```

---

## - maul,name="Maul (Gory Fur)",if=buff.1307881.up&!talent.raze.enabled&enemies.combat.8y<3&buff.ironfur.up&!var.heavy_incoming

`FerrazGuardianElune.yaml` line 440

```
Dumping at 40 like SimC's raid APL measured -2.86% DungeonSlice
(+9.41% Patchwerk) — a raid-only gain. Do not "fix" this to match SimC.

--- Rage spenders. Split on talent.raze (parse-time redirect in SimC —
with it, EVERY Maul becomes Raze at any target count), never on enemy
count. Gory Fur (1307881, 3 spells share the name) spent on sight: +2.24%.
```

---

## st:

`FerrazGuardianElune.yaml` line 451

```
===========================================================================
ST — damage priority below the AoE threshold. Also covers the opener.
===========================================================================
```

---

## - 77758,name="Thrash (stacks)",range_check=mob_count_8y,if=cooldown.77758.ready&(dot.thrash.refreshable|dot.thrash.stack<5&talent.flashing_claws.rank=2|dot.thrash.stack<4&talent.flashing_claws.rank=1|dot.thrash.stack<3&!talent.flashing_claws.enabled)

`FerrazGuardianElune.yaml` line 458

```
Must stay a real if=: target_if is a SimC modifier that does NOT exist
in Simia (absent from all stepModifiers). Writing it drops the
condition silently and Thrash spams. Costs nothing to keep as if=
anyway — Thrash(Bear) is PBAoE, no other target to retarget to.
```

---

## - mangle,name="Mangle (burst)",if=(buff.incarnation_guardian_of_ursoc.up|buff.berserk.up)&buff.ursine_potential.stack<6&talent.wildpower_surge.enabled

`FerrazGuardianElune.yaml` line 464

```
Dead while Wildpower Surge is untalented (removing measured -0.04%, nothing).
```

---

## - mangle,name="Mangle",if=(buff.incarnation_guardian_of_ursoc.up|buff.berserk.up)|((rage<88)&!talent.fount_of_strength.enabled)|((rage<83)&!talent.fount_of_strength.enabled&talent.soul_of_the_forest.enabled)|((rage<108)&talent.fount_of_strength.enabled)|((rage<103)&talent.fount_of_strength.enabled&talent.soul_of_the_forest.enabled)

`FerrazGuardianElune.yaml` line 467

```
Free in burst, else gated on rage headroom. Four numbers cover Fount of
Strength/SotF combos; live branch on this build (no Fount, yes SotF) is rage<83.
```

---

## - moonfire,name="Moonfire (GG proc)",if=buff.galactic_guardian.up&target.valid

`FerrazGuardianElune.yaml` line 471

```
Placed after Mangle, not at the top of `bear` — proc lives long enough
to wait a GCD; jumping the queue cost 2.95%.
```

---

## - 213764,name="Swipe (filler)"

`FerrazGuardianElune.yaml` line 476

```
Numeric id: "swipe" also matches the Cat version.
```

---

## aoe:

`FerrazGuardianElune.yaml` line 479

```
Same as `st` with both Thrash lines promoted above Moonfire, no Lunation
slot — Swipe beats single-target Moonfire at several targets.
```

---

## main:

`FerrazGuardianElune.yaml` line 491

```
Entry point: first matching line wins the GCD.
```

---

## - return,if=player.channeling

`FerrazGuardianElune.yaml` line 493

```
Convoke is a channel and nothing here ever wants to break it. Bare
player.channeling, the shape every official rotation in simia_data_dump
uses — see FerrazRestoDruid.yaml, where a narrower id-based guard failed
open often enough to clip Convoke in a real key.
```

---

## - bear_form,range_check=none,if=buff.bear_form.down&!buff.cat_form.up&(target.attackable|enemies.40y)

`FerrazGuardianElune.yaml` line 503

```
!cat_form yields to the weave below so they don't fight each other.
```

---

## - cat_form,name="Cat Form (HotW)",range_check=none,if=var.hotw_weave&buff.cat_form.down

`FerrazGuardianElune.yaml` line 506

```
--- Heart of the Wild weave — biggest block in the file: -15%
DungeonSlice if removed. Cast by name AND cat-form morph id (1261868),
only one resolves per form. ---
```

---

## - bear_form,name="Bear Form (post-HotW)",range_check=none,if=buff.cat_form.up&(!cooldown_bypass.heart_of_the_wild.ready|health.pct<config.hotw_hp_pct|!target.valid|!target.attackable)

`FerrazGuardianElune.yaml` line 512

```
Escape hatches back to Bear if the cast is blocked, HP drops, or target dies mid-weave.
```

---

## - return,if=!player.combat

`FerrazGuardianElune.yaml` line 516

```
--- COMBAT WALL. Nothing below this line runs out of combat. ---
Everything above it is what a tank may do before the pull: the engine,
Mark of the Wild, entering Bear Form, the Heart of the Wild weave (which
carries its own player.combat gate in var.hotw_weave) and the Moonfire
mouseover pull directly above — that one is a DELIBERATE pull, kept above
the wall on purpose and switchable with config.allow_pull_with_mo.

player.combat, NOT player.auto_combat. The catalog defines the second as
a "Config-based auto-combat check", not combat state; using it here is
the bug that silently disabled four rotations in this repo.
```

---

## - call_action_list,name=defensives

`FerrazGuardianElune.yaml` line 530

```
NOTE: there used to be a `return,if=auto_combat.player` here, meant to
hand control to Simia's auto-combat driver. That expression does not
exist (it is player.auto_combat reversed), so it never evaluated true
and the line was dead — which is the only reason the rotation worked.
"Fixing" the spelling made it live, and since player.auto_combat is a
config-based check that reads true in normal use, it aborted main
before defensives and all damage. Removed. Do not add it back.
```

---

## - quaking_palm,if=interrupt.cc.check

`FerrazGuardianElune.yaml` line 545

```
Racial/profession stuns — only one exists per character, rest never resolve.
```

---

## - growl,name="Taunt",if=target.threat<2&target.valid&target.threat!=-1&!player.inraid

`FerrazGuardianElune.yaml` line 552

```
Taunt (dungeon/M+ only). !player.inraid stops it ripping a boss off the other tank.
```

---

## - ironfur,use_off_gcd=1,delay=300,if=buff.ironfur.remains<2|rage>=80

`FerrazGuardianElune.yaml` line 560

```
Second Ironfur trigger outside `bear`, so armour tops up on GCDs the
damage lists own. Overlaps the bear-list lines on purpose.
```

---

## - call_action_list,name=cooldowns

`FerrazGuardianElune.yaml` line 566

```
--- Damage priority ---
```


---

## Moved out of the YAML on 2026-08-28

The rotation files had grown back to roughly half comment while the root
cleanse and Incarnation work was going on. These blocks were trimmed to a
line or two each in the YAML; the full text is kept here.

---

### version: "1.9.1"

`FerrazGuardianElune.yaml` line 1

```
=============================================================================
Guardian Druid Ferraz M+ - spec 104 - patch 12.1.
=============================================================================

Lists (entry point: main):
  engine                  set_tank_var            defensives              cooldowns
  bear                    st                      aoe                     main

WHY ANY OF IT IS THE WAY IT IS: .agents/rationale/GuardianElune.md
That file carries every measurement, every rejected alternative and every
bug this file has already been through. Read it before changing a line -
most of what looks improvable here was tried and reverted.
=============================================================================
```

## HotW weave: added the forward-looking gates on 2026-08-30 (1.11.0)

Reported symptom: the weave fires at bad moments — the character drops to Cat
Form right as the tank is about to be hit.

Cause: `var.hotw_weave` only asked *"am I healthy right now?"*
(`health.pct>=config.hotw_hp_pct`). Nothing in the gate looked forward. The file
already computed two damage predictors and used neither here:

- `var.heavy_incoming` (`incoming.mitigated.pct>=config.ironfur_dmg_pct`,
  defined for the rage-routing decision)
- `variable.tank_buster_remains` (Encounter Timeline, set in `set_tank_var`,
  consumed only by the Barkskin `spell_override`)

At 100% HP with a swing inbound the old gate passed, so the weave shed Bear
armour and Bear stamina at the worst possible instant.

Three checks added, one config each so any of them can be set to 0 to restore
the previous behaviour:

| Check | Config | Default | Reason |
|---|---|---|---|
| `buff.ironfur.remains>=config.hotw_ironfur_remains` | `hotw_ironfur_remains` | 4 | Was `buff.ironfur.up`, which accepts 0.3s left. The weave costs 3-4 GCDs (Cat Form, HotW, morph, Bear Form), so a nearly-expired Ironfur drops mid-weave. |
| `!var.heavy_incoming` | reuses `ironfur_dmg_pct` | 20 | Predicted damage. |
| `variable.tank_buster_remains>config.hotw_buster_window` | `hotw_buster_window` | 6 | Covers the weave duration plus a GCD of margin. `set_tank_var` is called at the top of `main`, above the weave lines, so the value is fresh on the same pass. |
| `target.time_to_die>=config.hotw_min_ttd` | `hotw_min_ttd` | 10 | HotW lasts 45s. Spending it on a pack about to die throws the cooldown away. |

**Not measured, and not measurable here.** SimC models neither
`incoming.mitigated` nor `encounter.next_tank` — it treats both as permanently
false, so `var.heavy_incoming` and the buster gate are inert in every sim this
repo can run. Only `target.time_to_die` and the Ironfur-remains check have any
sim effect at all, and both can only *reduce* weave count. This is a survival
change that is invisible to the sim and whose DPS cost is bounded by the real
time the gates spend blocking. Judge it in game, not in a profileset.

The `Bear Form (post-HotW)` escape hatch was deliberately left alone. It already
bails on HP, target validity and melee range; adding the buster check there
would be right in principle, but the escape only matters once the weave has
started, and holding the *entry* is the cheaper fix.

## Trinkets: dropped `.sync` for a plain TTD gate on 2026-08-30 (1.12.0)

Was:

```yaml
- trinket_1,if=trinket_1.sync
- trinket_2,if=trinket_2.sync
```

Two bare lines, no config, no TTD, no on-use guard — the only one of the eight
rotations in this repo with nothing configurable about trinkets.

`trinket_X.sync` is not just "off cooldown". Per `_trinkets.yaml`, it is that
file's per-item logic **AND** a burst check, and per `_spells.yaml` the burst
window for a Guardian is exactly:

```yaml
- buff.berserk.remains>=5
- buff.incarnation_guardian_of_ursoc.remains>=5
```

**Heart of the Wild is not in `burst_buffs`.** And the `cooldowns` list here
deliberately withholds Berserk and Incarnation while the HotW weave is pending:

```yaml
- berserk,if=target.valid&(!config.auto_hotw|!talent.heart_of_the_wild|!cooldown_bypass.heart_of_the_wild.ready)
```

So HotW ready → Incarnation held → no burst buff → the trinket is held with it.
The biggest damage window in the file (−15% DungeonSlice if removed) got no
trinket support at all.

This is the same trap the combat potion already hit and already documented:
`potion_sync_burst` OFF measured **+1.89%**, for exactly this reason. The
trinket lines had no equivalent escape hatch.

### The gear as it stands

| Slot | Item | |
|---|---|---|
| 1 | Tattered Amani War Banner (273797) | on-use, 15s buff / 90s CD, listed in `_trinkets.yaml` with `check_burst: true` |
| 2 | Gaze of the Alnseer (249343) | **passive** — SimC recognises the item but it produces no action and no buff, so the line was inert either way. Not listed in `_trinkets.yaml`, which means it would default to the burst check too |

Opportunity cost, 300s Patchwerk on SimC's own APL (which uses the banner
freely): banner 3.75 casts against Incarnation 3.03 casts at 33.9% uptime.
Chained to burst the banner caps at ~3 and only when the two align — roughly
20% of its uses lost on a long single-target fight, and worse in M+ where pulls
are short and Incarnation is being held on purpose.

**That bound is not a measurement of the gate.** SimC has no `.sync`; it is a
Simia-side concept. Those counts say how much room the banner has, not what our
condition did with it.

### What replaced it

```yaml
trinkets_ttd_ok: (target.boss|target.time_to_die>=config.ttd_trinkets|fight_remains>=config.ttd_trinkets)

- trinket_1,name="Trinket 1",if=trinket_1.ready&var.trinkets_ttd_ok
- trinket_2,name="Trinket 2",if=trinket_2.ready&var.trinkets_ttd_ok
```

`ttd_trinkets` defaults to 10s, matching Balance and Feral. Same variable shape
as those files, so the three read alike.

Deliberately **not** added, because the instruction was TTD and only TTD:
`use_trinket_1`/`use_trinket_2` on/off switches (the other seven rotations have
them, this one still does not), and any burst alignment — including the middle
option of `trinket_1.sync|buff.heart_of_the_wild.up`, which would have kept
Simia's per-item logic while letting the HotW window through.

Trinkets now fire on cooldown, subject only to fight length. On a passive
trinket the line simply never resolves.

## Frenzied Regeneration reads effective health here, raw everywhere else — 2026-09-01 (1.13.0)

```yaml
- frenzied_regeneration,range_check=none,if=health.effective.pct<=config.frenzied_regeneration_hp_pct&buff.frenzied_regeneration.down
```

Every other druid rotation in this repo gates Frenzied Regeneration on
`health.pct`. This one is the deliberate exception.

`health.effective.pct` is not what its name suggests to most readers. The
catalog defines it as:

```
healthPct - healAbsorbPct + incomingHealsPct   ("Healer triage metric")
```

It has nothing to do with predicted incoming damage — that is
`incoming.mitigated.pct`, which the Barkskin and Survival Instincts lines use.
What it adds is **heals already in flight toward you**, and what it subtracts is
heal-absorption.

Why the tank is the exception: a Guardian has a healer actively topping them,
so a dip in the raw bar is frequently already answered by a heal mid-air.
Reacting to the raw number spends a Frenzied Regeneration charge on a bar that
was about to refill anyway. A DPS or a healer druid has no such stream, so raw
health is the honest reading for them.

The heal-absorb half cuts the other way and is also right here: with an absorb
debuff on the tank, effective drops below raw and the charge comes out
*earlier*, which is exactly when it is needed.

The slider description says which metric it reads, because 75 against effective
health is not 75 against the raw bar and nothing else in the UI would tell you.

Unmeasured, like everything else in this file's defensive block — SimC has no
healer, so `incomingHealsPct` is permanently zero there and the two metrics are
identical in every sim this repo can run.


## Trinkets and potion ride the Incarnation window — 2026-09-03 (1.14.0)

Requested: both should fire with Incarnation, and only in combat.

```yaml
burst_active: buff.incarnation_guardian_of_ursoc.up|buff.berserk.up

- trinket_1,name="Trinket 1",if=trinket_1.ready&player.combat&var.trinkets_ttd_ok&(!config.trinket_sync_burst|var.burst_active)
- combat_potion,name="Combat Potion",if=config.use_potion&combat_potion.ready&player.combat&(!config.potion_sync_burst|var.burst_active|fight_remains<=30)
```

Two of the three asks were already true and are now explicit rather than
incidental:

- **Only in combat.** The trinket lines sit below `main`'s combat wall, so they
  were already unreachable out of combat — by *position*. `player.combat` is
  now on the line itself, because these are exactly the lines someone moves.
- **The potion already synced.** `potion_sync_burst` has defaulted to on since
  1.1; the change is cosmetic, swapping the inline buff pair for the new
  `var.burst_active` so both lines read the same.

The real change is the trinkets, which were TTD-only by an explicit earlier
decision. `trinket_sync_burst` ships **on**, with the old behaviour one
checkbox away.

### Measured: the sync costs nothing here

DungeonRoute, a stripped APL where the trinket condition is the only variable:

| Trinkets | DPS |
|---|---|
| free, TTD only | 37,789 ± 94 |
| **synced to Incarnation** | 37,576 ± 71 |

Difference 212 against a 236 threshold — **not significant**.

**Two limits on that number.** The APL is a bare-bones priority written to
isolate one condition, not the real rotation, so the absolute DPS is nowhere
near what this file produces. And `sim/dungeon_route.simc` has health pools
calibrated to a ~144k Balance profile, so a 37k Guardian stretches every pull
well past what the route was shaped for. It bounds the change as "not a large
loss"; it does not prove neutrality.

### The standing argument against, which has not gone away

`potion_sync_burst`'s own description records that turning the sync **off**
measured **+1.89%**, because this file holds Berserk and Incarnation for the
Heart of the Wild weave:

```yaml
- incarnation_guardian_of_ursoc,if=target.valid&(!config.auto_hotw|!talent.heart_of_the_wild|!cooldown_bypass.heart_of_the_wild.ready)
```

Incarnation only fires while HotW is *not* available. Anything synced to
Incarnation inherits that hold. That is the exact reasoning that removed
`.sync` from the trinkets in the first place, and it applies to this change
too — the new measurement says the cost is small, not that the argument was
wrong.

Both switches are independent and both default on. Turning either off restores
the previous behaviour for that item alone.


### The trinket TTD gate is gone — 1.15.0

```yaml
- trinket_1,name="Trinket 1",if=trinket_1.ready&player.combat&(!config.trinket_sync_burst|var.burst_active)
```

`var.trinkets_ttd_ok` and the `ttd_trinkets` slider are removed with it — both
were dead the moment the line stopped reading them, and a slider that moves
nothing is worse than one fewer slider.

The reason it stops making sense once the trinkets follow Incarnation:
**Incarnation has no TTD check of its own.**

```yaml
- incarnation_guardian_of_ursoc,if=target.valid&(!config.auto_hotw|!talent.heart_of_the_wild|!cooldown_bypass.heart_of_the_wild.ready)
```

So on a pull shorter than the slider, the burst opened and the trinket sat it
out — two cooldowns that had just been tied together pulling in opposite
directions. One gate for the pair, and the pair is Incarnation.

Unmeasured, and not worth measuring: the change only affects pulls short enough
to trip a 10s TTD gate, which the DungeonRoute file's own comment says is not
what its health pools are shaped for.

---

## O que o Heart of the Wild virou no 12.1 — e a armadilha do spell id (2026-09-04)

Ponto de partida: um log do Knowmedruid (Guardian de topo, Altar of Fangs, 28,8 min,
`WarcraftLogs/Druid/Guardian/Altar of Fangs/`) foi analisado para comparar com este
arquivo. A análise inicial concluiu, errada, que ele fazia um weave de Cat Form para
lançar **Feral Frenzy** e que este arquivo tinha uma lacuna por não ter linha nenhuma
dessa habilidade. Não tem lacuna: a linha 482 já é exatamente isso.

**O HotW não é mais um buff.** Consultado pelo id correto:

```
Name        : Heart of the Wild (id=1261867)  [tree=class, row=10, col=5]
Cooldown    : 120 seconds
Duration    : 1 second
Description : "Perform a powerful off-role ability depending on your
               currently active shapeshift form."

Name        : (id=1261868)
Triggered By: Cat Form (768)
Attributes  : Do Not Log (8)
Effect #2   : Periodic Dummy every 0.2 seconds, Base Value 300
```

É um botão de 120s que executa a habilidade off-role da forma atual. Em Cat Form,
**isso É o Feral Frenzy** — o 1261868 é o morph, e é por isso que a linha se chama
"Heart of the Wild (cat morph)".

### A armadilha

Consultar `spell.name=heart_of_the_wild` devolve o **id 108291**, que é o HotW
antigo: 300s de cooldown, 45s de duração, "+30% de dano das magias de Balance,
Starsurge instantâneo". Esse não é o talento deste build. O daqui é o **1261867**.

Quem cair no 108291 vai concluir três coisas erradas de uma vez: que o cooldown é
300s, que existe um buff de 45s para manter, e que a janela de gato serve para
lançar magias de Balance. Consulte sempre pelo id, nunca pelo nome:

```bash
./sim/tools/simc-*/simc.exe "spell_query=spell.id=1261867"
```

### O que isso invalida neste próprio documento

Duas afirmações da seção "HotW weave: added the forward-looking gates on 2026-08-30"
descrevem o HotW antigo e estão erradas:

| Afirmação | Realidade |
|---|---|
| "The weave costs 3-4 GCDs (Cat Form, HotW, morph, Bear Form)" | Shapeshift é off-GCD e só um entre HotW/morph resolve por forma: **1 GCD**. Medido no log: 1,10-1,20s de Cat Form nas 6 janelas |
| "HotW lasts 45s" (justificativa do `hotw_min_ttd`) | Duração é **1 segundo**. Não existe buff para manter |

O gate `hotw_min_ttd` continua defensável — não gastar um cooldown de 120s num pacote
que já vai morrer — mas o motivo escrito está errado, e a mesma frase está no
`description` do config `hotw_min_ttd` no YAML.

### O log confirma o desenho daqui

Seis janelas de Cat Form em 28,8 min, cada uma com exatamente um Feral Frenzy dentro,
todas de 1,10-1,20s. Os ticks caem a +352/+555/+758/+961/+1206ms — 0,2s de intervalo,
batendo com o `Periodic Dummy every 0.2 seconds`. Um dos intervalos entre janelas é de
125,2s, que só encaixa porque o cooldown é 120s.

Ele fez 6 usos onde o cooldown permitiria ~14. Os gates de segurança de um Guardian de
topo são tão conservadores quanto os daqui.

### Por que o log parecia dizer o contrário

Três coisas escondem esse mecanismo de quem analisa o log:

1. **O 1261868 tem o atributo `Do Not Log (8)`.** Nenhum evento de "Heart of the Wild"
   aparece no log inteiro — nem por nome, nem por id. Ausência dele não é evidência.
2. **O Feral Frenzy resultante não gera evento `cast`** — só damage, applydebuff e
   resourcechange. Uma análise filtrada em `type=='cast'` não vê nada.
3. O export usado era só do `sourceID` 4 (69209 de 69209 eventos), então Starsurge
   (197626, que é talento **de classe** disponível ao Guardian) e Fury of Elune
   (211545, proc do Boundless Moonlight) parecem de outro jogador ou de Moonkin.
   Não são: **Moonkin Form tem 0 eventos no log**. Tudo sai passivo, em Bear.

### O SimC não mede nada disso

O módulo Guardian abstrai a janela inteira num pseudo-ataque `heart_of_the_wild_cat`
(8,3% do dano, 5 combo points, `TickCount=28`). Adicionar uma linha `feral_frenzy` ao
APL traduzido é aceito pelo parser mas **nunca executa** — não aparece no breakdown de
dano, e o delta fica em ruído (+97 DPS contra barra combinada de ±362, Patchwerk,
build 7d86fb9). Não tente medir o conteúdo da janela de gato por profileset.

### `hotw_ironfur_remains` removido — 1.16.0 (2026-09-04)

Consequência direta da seção acima. O gate exigia 4s de Ironfur sobrando antes de
sair de Bear, e a justificativa escrita era "the weave costs 3-4 GCDs, so a
nearly-expired Ironfur means the armor drops while you are in Cat".

O weave não custa 3-4 GCDs. Shapeshift é off-GCD e só um entre `heart_of_the_wild`
e o morph `1261868` resolve por forma, então é **1 GCD**. Medido nas seis janelas do
log do Knowmedruid: 1,10-1,20s cada. Segurar 4s de armadura para uma viagem de 1,15s
era margem de 3x, e cada bloqueio custava uma janela inteira de Feral Frenzy.

Removidos juntos: o bloco de config e o termo
`buff.ironfur.remains>=config.hotw_ironfur_remains` da `var.hotw_weave`. Um slider
que só bloqueia com premissa errada é pior do que um slider a menos.

O que continua segurando o weave: `hotw_hp_pct` (80), `!var.heavy_incoming`,
`hotw_buster_window` (6) e `hotw_min_ttd` (10). O gate de HP e os dois preditivos
cobrem o caso real — não sair de Bear com pancada chegando — sem depender da duração
restante da armadura.

**Não medido.** Os dois preditivos são inertes no SimC, e o custo do gate era tempo
de bloqueio em jogo, não DPS de profileset. A justificativa aqui é a aritmética do
GCD, não um número de sim.

---

## Dois gates de posicionamento — 1.17.0 e 1.18.0 (2026-09-04)

Pedidos do Ferraz, no mesmo dia em que o morph do HotW foi descoberto. Os dois
atacam o mesmo problema por ângulos diferentes: **cooldown gasto enquanto se corre
entre pacotes não é cooldown gasto**.

### `hotw_min_standing_time` — o weave espera você parar (1.17.0)

```yaml
player.standing.time>=config.hotw_min_standing_time    # slider 0-10, default 2
```

`player.standing.time` é "Seconds spent standing still" no catálogo. A `var.hotw_weave`
já tinha `target.in_melee`, que responde *"o alvo está ao alcance agora?"* — e não
responde *"vou continuar ao alcance no próximo segundo?"*.

Isso importa porque o morph é Feral Frenzy: **5 yards, cinco ticks a cada 0,2s**. Não é
instantâneo. Sair andando no meio do canal perde os ticks restantes, e o cooldown de
120s já foi. Estar parado há 2s também significa que o pacote está parqueado em cima de
você, que é quando o weave vale.

Espelha `inc_min_standing_time` da `FerrazBalance.yaml` — mesma expressão, mesmo default
2, mesma faixa. Os dois arquivos resolvem o mesmo problema do mesmo jeito de propósito.

### `cds_require_melee` — cooldowns exigem alvo em melee (1.18.0)

```yaml
melee_engaged: "!config.cds_require_melee|enemies.combat.8y>=1"    # checkbox, default ON
```

AND-ado em **quatro** linhas: `trinket_1`, `trinket_2`, `combat_potion` e o par
`berserk` / `incarnation_guardian_of_ursoc`.

O par entra junto porque Berserk e Incarnation são talentos mutuamente exclusivos e o
arquivo os trata como um slot só. Gatear só um faria um build de Berserk se comportar
diferente de um de Incarnation sem nenhum motivo.

**Por que `enemies.combat.8y>=1` e não `target.in_melee`:** num M+ o alvo atual é
frequentemente um caster longe enquanto o resto do pacote está em cima de você.
`target.in_melee` seria falso ali e o burst inteiro seria pulado — falso negativo caro.
O contador de 8y é o mesmo que `var.aoe_mode` e o auto-target da engine já usam, então
"range melee" quer dizer uma coisa só no arquivo inteiro.

**Filtrado por combate de propósito.** `enemies.combat.8y`, não `enemies.8y` cru. São
cooldowns de combate e não podem armar num pacote ainda não puxado — o oposto exato da
linha `bear_form` do `main`, que usa o contador cru justamente por rodar antes do pull.

Um checkbox para os quatro em vez de quatro sliders: o comportamento antigo volta de uma
vez só.

### O linter pegou um arquivo que não carregaria

A primeira versão da variável foi escrita sem aspas:

```yaml
melee_engaged: !config.cds_require_melee|enemies.combat.8y>=1
```

`!` é indicador de YAML. `lint_rotations.py`:

```
error  YAML does not parse - Simia will not load this file: expected ' ', but found '|'
error  value starts with YAML indicator '!' - wrap the whole value in double quotes
```

Não é o valor que quebra, é o **arquivo inteiro** que deixa de carregar. Qualquer
variável ou override que comece com `!` vai entre aspas duplas, como os
`spell_overrides` já fazem. Rodar o linter antes de terminar a edição não é formalidade.

### Nenhum dos dois é mensurável

`player.standing.time` e `enemies.combat.8y` não existem no SimC — a tradução em
`sim/apl/ferraz.simc` não tem nem posicionamento nem deslocamento entre pacotes, e no
Patchwerk o alvo está sempre em melee. Um profileset não consegue nem reproduzir o
problema que estes gates resolvem, muito menos medir a solução. Julgue em jogo, com
`/simia snapshot` correndo entre pacotes.

---

## 4.0.0 (2026-10-23) — hold do Incarnation limitado, MotW só fora de combate, limpeza

Revisão completa pedida pelo Ferraz, mesmo critério das rotações de healer. O que mudou:

### Incarnation não fica mais preso pelo HotW

Antes, Berserk/Incarnation esperavam enquanto `cooldown_bypass.heart_of_the_wild.ready`.
O weave tem travas próprias (delay de 8s, 2s parado, HP mínimo, dano pesado previsto,
buster em 6s, TTD do alvo, alvo em melee) que foram entrando **depois** da medição de
+0,95% que justificou o hold (1.11.0 e 1.17.0). Com HotW pronto e weave bloqueado,
Incarnation esperava sem prazo, e trinkets e poção sincronizados esperavam junto.
Incarnation dá vida máxima extra, então ficava segurado justamente sob pressão.

```yaml
burst_unblocked: "!config.auto_hotw|!talent.heart_of_the_wild|!cooldown_bypass.heart_of_the_wild.ready|(!var.hotw_weave&combat.time>=config.hotw_delay+config.hotw_max_hold)"
```

O hold continua no começo do pull, durante o `hotw_delay` mais `hotw_max_hold`
(slider novo, default 4), então a ordem medida HotW primeiro, Incarnation depois,
segue valendo no caso normal. Passado esse prazo, weave bloqueado libera o burst e o
HotW espera o Incarnation acabar (a `var.hotw_weave` já exige Incarnation fora).
Não medido: as travas que bloqueiam o weave são inertes no SimC.

### Outras mudanças

- `mark_of_the_wild` ganhou `!player.combat`. Ficava acima da trava de combate sem
  checar combate, então aliado ressuscitado em combate custava GCD antes das defensivas.
- `allow_pull_with_mo` agora vem desligado por padrão: ligado, passar o mouse em qualquer
  nameplate fora de combate puxa o pack. Quem já salvou o valor mantém o seu.
- Mangle: o ramo de 88 (e o de 108 com Fount) não excluía Soul of the Forest, então o
  limite com SotF era 88, não 83 como a entrada do Mangle acima afirma. Agora é 83. A
  linha antiga é idêntica à oficial e ao APL do SimC. Não medido.
- `Ironfur (Gory Fur)`: Ironfur com o proc 201671, que reduz o custo do próximo Ironfur.
  Paridade com a oficial.
- Wild Guardian com `!buff.1308647.up` (Answered Calling, o espírito de 8s), como a oficial.
- Moonfire do Galactic Guardian por ID 213708: o nome cobre também o talento passivo
  203964, mesma armadilha do Tree of Life da Resto Raid.
- Config reorganizado (seções, labels, descrições), chaves e defaults intocados exceto o
  pull por mouseover. `rage_deficit_maul` dizia "Lower = more aggressive", é o contrário.
- `name=` em todas as linhas de ação.

### Apontado na revisão e não alterado

- Override do Barkskin (hold de buster e de fim de luta) continua valendo para todas as
  linhas de Barkskin, inclusive as de emergência. A descrição dos sliders agora diz isso.
- Pool de rage do brez continua sem trava de alcance, combate ou rage: enquanto o mouse
  está no frame de aliado morto com Rebirth pronto, ele bloqueia Ironfur e Maul.
- Gate de 3 Ironfur no root cleanse: Ironfur empilha de verdade em jogo (confirmado pelo
  Ferraz), apesar do SimC mostrar `Stacks: 1 maximum` no 192081.


---

## v5.1.0 (2026-10-25): Heartstop Poison from 2 stacks

`FerrazGuardianElune.yaml`

```
The user reported the Guardian not dispelling Heartstop Poison. Two ids exist (simia_data_dump/_aura.yaml):
474515 (not in dispel_list, so dispelled by default) and 1216590 (Murder Row, stacking), which
_dispeldata.yaml gates at stacks.any>=4. Asked to dispel at 2 stacks in this rotation only, so the
dump is NOT edited; two engine lines read cycle.debuff.1216590.stacks.any>=2 (.any: the aura is not
ours) ahead of the generic "Remove Corruption" line. The self line (cycle=members, cycle.is_player)
is there because v5.0.0 replaced the old self-dispel with a single cycle=party line, and it is not
confirmed that cycle=party includes the player. Untested in game.
```


---

## v6.0.0 (2026-10-29): log comparison against the world #1 Guardian (Kirabearr_f1 vs Tassiana_f1)

`FerrazGuardianElune.yaml`

```
Same M+ dungeon, ~27 min each. Talents nearly identical (Elune's Chosen). He out-damaged the file by
53% (gear explains part: his trinkets 341 vs 321) and self-healed 39% more. The rotation-side causes:

                          Kirabearr   this file
  rage wasted at cap        0.6%       10.3%
  avg Ironfur stacks        3.88       3.02
  Thrash / Mangle per min   18.0/14.3  14.7/9.7
  Moonfire per min          13.4       19.9
  Frenzied Regen per min    4.1        1.8
  Dream Conduit spent       13/13      3/14 (11 expired, 60 s buff)
  Wild Guardian after Inc   0.1-0.2 s  0.2-26.4 s (35 s window)

1. Ironfur from 40 rage (>=80 while Answered Calling 1308647 is up; held while Dream Conduit 1308176
   is up), from the SimC 73a372b default APL. The old overflow line at rage>=80 kept rage at the cap,
   and Mangle's own gate (rage<83 with Soul of the Forest) then skipped Mangle, so the GCD went to the
   Lunation Moonfire filler.
2. Maul/Raze on Dream Conduit (SimC: maul,if=buff.dream_conduit.up&!fount&!answered_calling), after
   Thrash in st and aoe. The Maul awakens a guardian spirit: Thrash+Mangle reset, +30%, rage.
3. Wild Guardian on var.burst_active instead of buff.lunar_beam.up. It only goes out inside Incarnation
   (27/28 casts across both logs; one Kirabearr cast matched no window, likely a parse artifact); he presses it 0.1-0.2 s after Incarnation.
4. frenzied_regeneration_hp_pct 75 -> 85. FR is 10 rage with a 1 s CD in 12.1 (SimC spell data). He
   casts it 2.4x as often at the same ~50% overheal, so the extra casts heal real damage. No HP data in
   the logs; the threshold is a judgement, not a measurement.
5. aoe filler: Moonfire (Lunation) on GG proc / <3 targets / refreshable before Swipe (SimC default APL).
   Swipe stays unconditional as the last line: SimC gates it to >3 targets and idles at exactly 3, which
   in Simia would show no suggestion on a 3-mob pack (caught in review).
6. recommended_talents = his exact tree (Perfectly-Honed Instincts over Fluid Form; Astral Insight and
   Elune's Grace over Moondust and The Light of Elune), built from the exported string by flipping only
   differing nodes, validated by decoding back to his WCL tree and by SimC accepting it.

Note: Guardian Lunation is a FLAT Lunar Beam cooldown reduction; Moonfire spam does not speed it up.
Backup of v5.1.0: backups/FerrazGuardianElune_v5.1.0_2026-10-29.yaml (local). Untested in game.
```


---

## Mark of the Wild checks the whole group (2026-10-30)

```
Reported on Guardian: Mark of the Wild was not being cast. Every MotW line read only the player
(buff.mark_of_the_wild.down.any) or the action-bar glow, so with the buff on you nobody else got it.
Now also group.count(cycle.buff.mark_of_the_wild.down.any)>0, the check the official Simia
rotations (rotation_102..105) use. Same lastcast>=10 throttle.
```

---

## 8.0.0 (2026-11-05) — Mark of the Wild in combat

Asked for by the user, same as FerrazFeral 12.0.0: `Mark of the Wild (Combat)` on `var.motw_combat`.
Combat branch counts only living allies in range (`cycle.health.pct>0&cycle.range<=40`) and drops the
action-bar glow term, otherwise a dead or far member recasts it every 10 s. Unlike Feral it carries the
HotW weave safety (hotw_hp_pct, no heavy_incoming, tank buster beyond hotw_buster_window, not in
Incarnation/Berserk): if the cast takes you out of Bear Form, the next pass shifts back, and a tank
should only pay that when nothing is about to hit.

---

## cycle.is_player -> cycle.self (2026-11-14)

User: `cycle.is_player` is deprecated, use `cycle.self`. The catalog (lastUpdated 2026-10-24) still lists only
`cycle.is_player`; renamed on the user's word. If `cycle.self` does not resolve, every self line (self Lifebloom,
self Swiftmend, self dispels) reads false: check a /simia snapshot.

---

## 9.0.0 (2026-11-14) — Ironfur really off the GCD

The 7 Ironfur lines used `use_off_gcd=1`. The expression catalog lists it as "SimC off-GCD hint. Parsed,
ignored - use off_gcd=1 for real off-GCD handling" (already so in the 2026-10-24 catalog), so Ironfur was
an on-GCD action: it waited for the global and displaced a Mangle/Thrash/Moonfire. Now `off_gcd=true`.
SIMIA_DOCUMENTATION section 3 had listed `use_off_gcd=1` as "not confirmed to be the same"; it is not.

---

## 14.0.0 (2026-12-26) — off-GCD defensives, Barkskin emergency, burst TTD, no HotW hold

- Barkskin (22812) and Survival Instincts (61336) have no GCD in SimC spell data, but their lines had no
  off_gcd, unlike every other Ferraz file. Frenzied Regeneration does have a 1.5 s GCD: left alone.
- The Barkskin override also gated "Barkskin (HP)", so a predicted buster 1-34 s away blocked it at any
  health. barkskin_emergency_hp (45, a judgement, not measured) bypasses the whole override.
- burst_min_ttd: SimC uses 15 (`raid_event.pull.remains>=15`); default 25 so most of the 30 s window is used.
- Defaults for M+ 20+ at Ferraz's request, all judgement, none measured (SimC has no damage intake): barkskin_hp 60,
  barkskin_dmg 50, survival_instincts_hp 50, healthstone 50, health_potion 35, hotw_hp 85, hotw_buster_window 8.
  Left alone: Frenzied Regeneration 85 (from the top-1 log), SI predicted 40 (2 long charges), ironfur_dmg 20.
- Removed hotw_max_hold / burst_unblocked. SimC 518c670, gear of 2026-12-26, Patchwerk 240 s, no hold vs
  hold: 1T +0.2/+0.5%, 3T +1.5/+1.6%, 5T +1.4/+1.7% (two runs). Reverses the +0.95% that justified it.
  sim/ab_test.py agrees at 3T/5T (+1.0/+0.8%) but reads -1.1% at 1T; its APL predates Ironfur at 40 rage and
  Dream Conduit Maul, so it runs 13-16% under SimC and weighs less here.
  The hold also gave time to gather the pack, so burst_ok waits while player.moving.time>1, except at or
  below barkskin_hp_pct (Incarnation is max health). That part is not measurable in SimC.
- Same session, not adopted: rage into Maul instead of Ironfur (-0.3 to -5.6%), Moonfire over Swipe at 3T
  (about -1%). Wild Guardian on Lunar Beam and Mangle without the rage gate: noise.
- Talents: Raider.io top 400 Guardians, 366 readable with every key 22+; this exact build is the most common (76).

## 15.0.0 (2026-12-30) — "Barkskin (on CD)" removed

- The line only asked for Bear Form, so it spent Barkskin on the pull and on every cooldown, which made the
  HP and predicted-damage sliders mostly irrelevant. Reported in game by Ferraz. 14.0.0 made it worse by
  adding off_gcd and range_check=none to it. Do not bring it back: Barkskin is reactive here.

## 16.0.0 (2026-12-30) — staggered defensives, Lunar Beam needs an enemy in melee

- Low-health lines stagger Barkskin and Survival Instincts above defensive_stack_hp (30, a judgement). SI used to be
  listed first, so at or below its threshold both went out back to back. lastcast.X>=1 covers the buff delay, since
  both are off the GCD. Predicted lines still layer: incoming.mitigated already counts the active one.
- Lunar Beam reads var.melee_engaged like Incarnation. A mouseover Moonfire pull starts combat before the pack arrives.
- Known gap, left as is by Ferraz: root cleanse needs Barkskin or SI up, rare since 15.0.0 removed Barkskin on cooldown.
