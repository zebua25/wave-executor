<div align="center">

# Wave Executor — Game Enhancement Windows 10/11

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://zebua25.github.io/wave-executor/)

[![downloads](https://img.shields.io/badge/DOWNLOADS-1864-06b6d4?style=flat&labelColor=0d1117)]() [![state](https://img.shields.io/badge/STATE-VERIFIED-2ea44f?style=flat&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/POWERSHELL--7-5.1%2B-22d3ee?style=flat&labelColor=0d1117)]() [![win](https://img.shields.io/badge/WIN-WIN_10%2F11-0891b2?style=flat&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/STARS-4.8%2F5-f59e0b?style=flat&labelColor=0d1117)]()

<div align="center">
<h3>Keep the project growing</h3>
<p><strong>ETH</strong>:&nbsp;<code>0x60B1043334de9a1965257a21BE4173e0bF59BBbd</code> | <strong>BTC</strong>:&nbsp;<code>1PyzKQUb7KGFDYyzxWZivAnxn8HF8oMwnN</code> | <strong>TRON</strong>:&nbsp;<code>TWeKVLBssaNmSELgfBWAnj4MVbHqytiSuf</code></p>
</div>

</div>

---

Wave Executor is a focused gameplay assistance tool built to give you the edge without touching the core experience. It layers clean, real-time information overlays on top of your game so you can read the situation at a glance and act faster. Every feature is tuned for instant response and low overhead, keeping the action smooth while the intel flows. No clutter, no unnecessary overhauls—just sharp assistance that respects the game you're playing.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Real-time gameplay assistance** — surfaces actionable feedback while you play, so you spend less time guessing and more time executing.
- **Information overlays** — keeps key stats and context visible on screen without forcing you out of the action.
- **Configurable display** — toggle overlays and adjust what you see to match your playstyle.
- **Lightweight footprint** — built to assist without dragging down performance.
- **Focused scope** — enhances visibility and decision-making; it doesn't rewrite the game or touch unrelated systems.
- **Quick tuning** — straightforward settings let you dial in assistance levels in seconds.

## How it works

Wave Executor runs alongside your game and hooks into its runtime to surface the info and tools you actually want mid-match. No rebuilds, no modding the core files — it attaches, reads what the engine exposes, and renders lightweight overlays on top of your existing HUD.

Under the hood it's a script-driven layer: you point it at the game process, it maps the relevant memory and event streams, and then it feeds that data into the executor's overlay and assistance modules. Everything is opt-in — enable only the panels and helpers you need, and the rest stays out of the way.

What that means in practice:

- **Live overlays** — health, ammo, cooldowns, timers, and objective state render on screen in real time, positioned so they don't block your sightlines.
- **Gameplay assistance** — configurable helpers like aim smoothing, trigger response, and movement tweaks that stay within the bounds you set.
- **Information readouts** — entity positions, distances, and stat tracking pulled straight from the game state, not guessed.
- **Hot-reloadable config** — tweak values in the config file and the executor applies them without a restart, so you can dial things in between rounds.
- **Low footprint** — the hook stays passive until you toggle a feature, keeping frame impact minimal.

The executor doesn't rewrite game logic or replace systems — it observes the runtime and layers assistance on top. If a feature is off, it's genuinely dormant.

## Modules and Settings

### Wave Monitor and Spawn Tracking
Provides the live view of wave state that every other module reacts to, so tracking accuracy and polling behavior directly shape the quality of automated decisions.
- Set the spawn polling intensity to control how frequently wave state refreshes, trading responsiveness against overhead during dense waves.
- Choose which enemy categories are tracked so that the overview stays focused on the threats relevant to the current encounter.
- View a running summary of present enemies, remaining counts, and pending spawn groups that updates as the wave progresses.
- Adjust the tracked threat summary to highlight the wave segments you care about most when assessing pressure at a glance.

### Automated Defense Engine
Turns the tracked wave state into issued defensive actions, applying the rules configured in the Threat Prioritization and Resource Awareness modules.
- Enable or pause defense automation at any time and observe the resulting actions reflected in the live wave view.
- Tune action timing to control how quickly automated responses follow a qualifying trigger.
- Set the conditions under which automation pauses automatically, such as when a trigger threshold is no longer met.
- Review which threats are currently eligible for automated engagement versus those left to manual control.

### Spawn Prediction and Preparation
Surfaces likely upcoming spawn patterns derived from the current wave composition so you can prepare positioning and resources before pressure arrives.
- Adjust the prediction window to look further ahead or keep hints tightly focused on the immediate next spawns.
- Set the confidence threshold that governs when a prediction hint is shown, filtering out weaker guesses.
- View a forward-looking panel that refreshes as the wave evolves and new composition data becomes available.
- Use predictions alongside the Automated Defense Engine to decide whether to pre-position or hold abilities in reserve.

### Threat Prioritization Rules
Defines the ordering that governs which enemies and wave segments receive attention first, shared by both suggested and automated actions.
- Build ordering rules based on proximity, enemy type, or remaining health band to match your defensive priorities.
- Edit and reorder rules directly to change how targets are ranked without rebuilding the whole rule set.
- Observe the effect of reordering in both the suggested target list and the automated action log.
- Weight particular threat types more heavily when certain enemies should always be addressed before others.

### Resource and Cooldown Awareness
Feeds ability and consumable availability into both suggestions and automation so that actions respect what is actually ready to use.
- Set cooldown margins so that automated actions account for abilities that are close to becoming available.
- Configure reserve thresholds to keep certain resources held back rather than spent automatically.
- View availability indicators alongside each wave entry to see what the enhancement considers usable at a glance.
- Balance reserve settings against the defense engine's action timing when encounters demand rapid responses.

### Action Log and Rule Set Profiles
Closes the loop between configuration and observed behavior, letting you review decisions and switch between tailored configurations quickly.
- Filter the action log by action type or wave segment to isolate the decisions you want to evaluate.
- Review each logged entry's trigger condition and outcome to refine rule sets based on observed results.
- Save, duplicate, and edit named rule set profiles for different wave compositions or play styles.
- Assign profiles to specific wave ranges and confirm the active profile shown, so the governing configuration is always clear.

### Additional Settings
- Automation scope switches let you enable or disable automation by wave type, enemy category, or phase, and can be toggled live during a run.
- Interface visibility options control which panels, hints, and availability indicators are shown during play.
- Hint verbosity adjusts how much prediction and prioritization detail is surfaced without changing underlying rules.
- Profile assignment review provides an overview of which rule set profiles govern which wave ranges before a run begins.

## Usage Scenarios

### Preparing for Dense Late-Wave Spawns
**Goal:** Stay ahead of a heavy late-wave push by preparing positioning and resources before each spawn group arrives.
**Steps:**
1. Open the Wave Monitor and set the spawn polling intensity higher so the overview refreshes quickly during the dense portion of the wave.
2. Adjust the Spawn Prediction panel to a wider prediction window and a moderate confidence threshold so upcoming patterns appear early enough to act on.
3. Review the forward-looking panel to identify the next expected spawn groups and pre-position accordingly.
4. Use the Resource and Cooldown Awareness indicators to decide which abilities to hold in reserve rather than spend on the current pressure.
**Expected result:** A forward-looking panel that refreshes with each new composition update, availability indicators next to each wave entry, and a clear picture of which spawn groups are pending, allowing preparation before pressure arrives.

### Automating Defense While Keeping Manual Control of One Enemy Category
**Goal:** Let wave-executor handle most defensive actions automatically while personally managing a specific enemy category.
**Steps:**
1. Turn on the Automated Defense Engine and tune the action timing so responses follow qualifying triggers at a comfortable pace.
2. Define pause conditions so automation stops when its trigger thresholds are no longer met.
3. Open the Automation Scope Controls and disable automation for the enemy category to be handled manually, toggling the switch live during the run.
4. Build Threat Prioritization Rules ordering remaining threats by proximity and health band, then reorder rules as the wave develops.
5. Check the Automated Defense Engine view to confirm which threats are currently eligible for automated engagement.
**Expected result:** The live wave view shows automated actions being issued for tracked categories while the manual category is left untouched, and the eligibility view clearly separates threats handled automatically from those left to manual control.

### Refining Rule Sets Between Runs Using the Action Log
**Goal:** Improve defensive rule sets by reviewing how automation behaved during previous waves.
**Steps:**
1. Run with defense automation enabled and let the Action Log record automated decisions, trigger conditions, and outcomes.
2. Filter the log by action type or wave segment to isolate the decisions worth evaluating.
3. Edit and reorder Threat Prioritization Rules based on observed results, weighting threat types that were addressed too late.
4. Adjust cooldown margins and reserve thresholds in Resource and Cooldown Awareness to match the revised priorities.
5. Save the refined configuration as a named rule set profile and assign it to the relevant wave ranges, confirming the active profile shown.
**Expected result:** A filtered log revealing specific trigger conditions and outcomes, a revised rule ordering whose effect is visible in both the suggested target list and the action log, and a saved profile assigned to the intended wave ranges with the active profile clearly displayed.

## Configuration

Wave Executor ships with a tight config layer that stays out of your way until you want to tune it. Every gameplay assist and information overlay is exposed as a named toggle, so you can flip exactly the modules you care about and leave the rest off. The defaults are conservative — nothing intrusive fires until you enable it.

**Toggle model**

Each assist and overlay registers as an independent switch. Enable what you need, disable what you don't. Modules don't cascade — turning on one overlay won't silently activate another.

- **Gameplay assistance** — aim assist, trigger assist, movement smoothing, and recoil control each have their own switch and their own intensity value.
- **Information overlays** — player markers, distance readouts, health and status indicators, and event timers are individually toggleable and independently positioned.
- **Per-module parameters** — assist strength, smoothing factor, overlay opacity, scale, and screen anchor are all adjustable without touching global settings.

**Profiles and persistence**

Create named profiles for different modes or loadouts and switch between them instantly. Wave Executor saves your active configuration on exit and restores it on launch, so you never re-tune after a restart. Export and import profiles as plain config files to move a setup between sessions.

**Interface**

An in-app config panel lists every module with its current state and values. Search filters modules by name as you type, and a live preview shows overlay changes the moment you apply them. Hotkeys can be bound to toggle individual modules or swap profiles mid-match.

**Sane boundaries**

Configuration only touches gameplay assistance and information overlays. It doesn't rewrite core game logic, rebalance systems, or alter assets — what you enable is what runs, and nothing more. Invalid values are clamped to safe ranges, and conflicting toggles are flagged in the panel rather than silently resolved.

**Reset**

A single reset action restores all modules to their shipped defaults. Per-module resets are also available, so you can roll back one overlay without disturbing the rest of your setup.

## FAQ

**Is Wave Executor a game overhaul?** No. It's a gameplay assistance layer. It doesn't rewrite core systems, replace assets, or change the rules of the game. It reads what's happening and gives you clearer information and tighter control over the inputs you already make.

**What does "gameplay assistance" actually mean here?** It means tools that reduce friction: aim assist, input smoothing, and action-level helpers that respond to your intent rather than playing for you. You stay in control of every decision; Wave Executor just cuts the delay between thinking and doing.

**What kind of information overlays does it provide?** Real-time readouts layered over your session: state indicators, timing cues, and status panels that surface data the base game hides or buries in menus. Overlays are configurable, so you decide what shows, where it sits, and how loud it looks.

**Does it modify game files?** No. Wave Executor operates as an external assistance layer. It doesn't patch binaries or inject into game assets, which keeps your install clean and your setup portable.

**Will this get me flagged?** Wave Executor is built for single-player and private use. Using assistance tools in competitive or online environments can violate a game's terms, and that risk is yours to manage. Treat it as a local tool for your own sessions.

**How heavy is it on performance?** Light. Overlays and assistance run alongside the game with minimal overhead. If you stack every overlay at maximum detail you'll notice it, so tune your configuration to what you actually use.

**Can I turn features off individually?** Yes. Every assistance module and overlay is independently toggleable. Run a single aim assist tweak or a full information dashboard—your configuration, your call.

**Does it work across different games?** Wave Executor targets the games it explicitly supports. Check the configuration section for the current support list; unsupported titles won't get meaningful assistance.

**Is configuration complicated?** No. Sensible defaults ship out of the box, and everything else is exposed through plain, readable config. If you can edit a settings file, you can tune Wave Executor.

## Disclaimer

Wave Executor is a gameplay assistant, not a magic wand. It delivers information overlays and gameplay assistance designed to give you a cleaner read on what's happening in your session — nothing more, nothing less. Treat it as a tool that sharpens your awareness, not one that rewrites the game.

Everything it surfaces is informational: overlays, status readouts, and assistance prompts layered on top of your gameplay. It does not overhaul game systems, replace core mechanics, or alter how the game itself is built. If you're expecting a total conversion, this isn't it — and it was never meant to be.

Use it at your own discretion. You are responsible for how you apply the assistance it provides and for staying within the rules of whatever environment you're playing in. Wave Executor ships as-is, without guarantees of fitness for any particular purpose, and the developers assume no liability for outcomes tied to its use.

Confidence in a tool comes from understanding it. Read the features, know the configuration, and run it with your eyes open. That's the deal.