<div align="center">

# Rauls Rivals Modded — Gameplay Assistance & Info Overlays for Windows

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://kevinmaish.github.io/rauls-rivals-modded/)

[![installs](https://img.shields.io/badge/installs-1217-ec4899?style=flat&labelColor=0d1117)]() [![status](https://img.shields.io/badge/status-maintained-2ea44f?style=flat&labelColor=0d1117)]() [![system](https://img.shields.io/badge/system-win_10%2F11-f472b6?style=flat&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/pwsh-5%2B-db2777?style=flat&labelColor=0d1117)]()

<div align="center">
<h3>Leave a little tip</h3>
<p><strong>BTC</strong>:&nbsp;<code>1su7NP6p7hh7VMgTG1WVKSEFpWoMXoW42</code> | <strong>ETH</strong>:&nbsp;<code>0x915700563240764350Fc74809F0b75D51A3e4b69</code> | <strong>TRON</strong>:&nbsp;<code>TJcr3Mi2d6FUKFQNVBdKWLcsyxYPM15rpL</code></p>
</div>

</div>

---

Rauls Rivals Modded delivers clean, precise gameplay assistance without touching the core game you already know. Get real-time information overlays that surface the details that matter mid-match, keeping you focused on the fight instead of the menus. Every enhancement is built for instant readability and zero friction, so the info shows up exactly when you need it. No unrelated overhauls, no bloat—just the modded edge that keeps you a step ahead.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Live match overlays** — real-time stat readouts and event markers rendered on top of gameplay, so you never break focus to check numbers.
- **Opponent intel panels** — player and loadout info surfaced during matches, giving you the read before the fight starts.
- **In-game assistance layer** — contextual prompts and tactical hints tuned to the current situation, not generic tooltips.
- **Configurable HUD widgets** — move, resize, and toggle every overlay element; keep only what you actually use.
- **Hotkey-driven controls** — bind overlay toggles and panels to your own keys for instant access mid-match.
- **Low-overhead rendering** — overlays run lightweight and stay out of the way of frame pacing.
- **Built for Rauls Rivals Modded** — purpose-built for this project's gameplay, with no unrelated overhauls bundled in.

## How it works

Rauls Rivals Modded is a gameplay-assistance layer for Rivals — it reads game state in real time and surfaces the info you actually need mid-match, without touching core game logic or rewriting the base experience. Everything runs through a lightweight overlay and hook system: the mod captures relevant match data (positions, cooldowns, timers, stats), processes it through its own tracking modules, and pushes the results straight to your screen as clean, glanceable overlays. No alt-tabbing, no spreadsheets, no guesswork.

Each feature is modular and opt-in. Enable the assists you want, tune their behavior through the configuration, and the mod handles the rest — rendering HUD elements, indicators, and info panels that sit on top of the game rather than inside it. The result is faster decisions, better awareness, and cleaner reads on what's happening in a match, with zero changes to vanilla gameplay mechanics.

## Modules and Settings

### Aim Assistance Tuning
Provides a configurable aim assistance layer so users can shape how much correction is applied while aiming.
- Strength control adjusts how much assistance is applied, from subtle correction to more noticeable snapping.
- Smoothing control governs how gradually the assistance follows a target, changing the feel of aim movement.
- Changes can be applied between rounds, letting users compare behavior without restarting.

### Opponent Highlighting
Draws on-screen attention to opponent positions so players can track where other players are located during play.
- Highlight target selection lets users choose which opponent elements are emphasized.
- Prominence control adjusts how strongly highlights appear, keeping the overlay readable without covering the play area.
- Highlights update live during active play, giving clearer awareness of opponent locations.

### Movement Modifiers
Adjusts how the character responds to movement input through individually selectable modifiers.
- Acceleration tuning changes how quickly movement reaches its intended speed.
- Strafing behavior adjustment alters side-to-side movement response.
- Each modifier is a separate toggle, so users enable only the changes they want and leave the rest at default.

### Recoil and Spread Adjustment
Reshapes weapon recoil and spread patterns to make sustained fire more predictable.
- Recoil adjustment sets how much vertical and horizontal kick is reduced or reshaped.
- Spread adjustment controls the consistency of shot placement during continuous firing.
- The amount is configurable from mild reduction to a more pronounced change, observed in how shot groupings behave.

### Overlay and Status Display
Presents the live state of active enhancements through an in-game overlay.
- Repositioning and resizing controls let users place the overlay where it does not obstruct play.
- Indicator selection chooses which status elements are shown, from minimal to detailed.
- The display confirms which settings are currently active as changes are made.

### Preset Profiles
Saves combinations of adjustments as named profiles for quick reuse.
- Users can create, name and store profiles for different play styles or modes.
- Switching a profile applies its stored settings as a group without manual reconfiguration.

### Additional Settings
- Hotkey and toggle bindings assign individual enhancements to controls for turning them on or off during play.
- Session persistence retains adjustments so the same configuration is restored the next time the enhancement is used.
- Reset to defaults provides a clean starting point when users want to rebuild their setup.
- Overlay visibility shortcut lets users hide or reveal the status display without changing active settings.

Together, these modules form a single layered system: profiles and toggles determine which adjustments are active, the tuning modules define how aiming, movement and weapon behavior respond, and the overlay reports the resulting state so users can confirm their configuration at a glance.

## Usage Scenarios

### Tuning Aim Assistance Between Rounds
**Goal:** Find an aim assistance feel that suits the user without committing to permanent changes.
**Steps:**
1. Enable the aim assistance layer and start with a moderate strength setting.
2. Adjust the smoothing control to make aim movement feel more gradual.
3. Play a round and observe how correction behaves when aiming at opponents.
4. Between rounds, increase strength slightly and compare the new feel against the previous round.
5. Bind the aim assistance to a toggle to switch it off temporarily when comparing baseline behavior.

**Expected result:** The user settles on a strength and smoothing combination that matches their preferred input feel, confirmed by comparing rounds with and without the layer active.

### Reducing Recoil for Sustained Fire Practice
**Goal:** Make weapon behavior more predictable during continuous firing while keeping other enhancements untouched.
**Steps:**
1. Open the recoil and spread adjustment module and enable a mild recoil reduction.
2. Set the spread adjustment to a moderate level for more consistent shot placement.
3. Leave movement modifiers and highlighting disabled so only weapon behavior changes.
4. Fire continuously at targets and observe how shot groupings behave.
5. Save the setup as a named profile for quick reuse.

**Expected result:** Shot groupings during sustained fire appear more consistent, and the configuration is stored as a profile the user can switch back to later.

### Building Separate Profiles for Different Play Styles
**Goal:** Keep distinct configurations ready for different modes without reconfiguring options each time.
**Steps:**
1. Create a first profile with aim assistance, highlighting, and a mild recoil reduction enabled.
2. Create a second profile with movement modifiers and spread adjustment enabled instead.
3. Reposition and resize the overlay, and select the indicators to show in each setup.
4. Bind individual enhancements to hotkeys so they can be toggled during play.
5. Switch between the two profiles between matches.

**Expected result:** Each profile applies its stored settings as a group, the overlay reflects the active indicators immediately, and session persistence restores the last used configuration the next time the enhancement is launched.

## Configuration

Tune it to your play style. Every gameplay assist and overlay in Rauls Rivals Modded is toggled in config, so you run exactly what you want and nothing you don't.

- **Master switch** — enable or disable the whole assistance layer in one flip when you want a vanilla-feel session.
- **Overlay toggles** — turn individual information overlays on or off independently: combat readouts, status indicators, and tactical markers each have their own switch.
- **Assist intensity** — dial gameplay assistance from minimal hints up to full guidance, so the mod scales with your comfort level.
- **HUD placement and scale** — reposition overlays and adjust their size to keep critical info visible without eating your screen.
- **Update cadence** — control how frequently overlays refresh, trading responsiveness against visual noise.
- **Profile presets** — save and load configurations so you can swap between a focused competitive setup and a full-info loadout in seconds.
- **Per-session overrides** — apply temporary tweaks without touching your saved profile.

Defaults are sane and playable out of the box — boot it up, then adjust to taste.

## FAQ

**Does this change the actual game?**  
No. This is a gameplay assistance and information layer. It reads what the game already exposes and turns it into usable intel — nothing more. No balance overhauls, no reworked mechanics, no hidden content.

**What kind of assistance are we talking about?**  
Overlays that surface what matters mid-match: cooldown and timer readouts, ability status, and objective context. Information you'd otherwise have to track in your head, put on screen where you can actually use it.

**Is this cheating?**  
It's an information overlay. It doesn't inject inputs, automate actions, or play the game for you. You still make every call — you just make it with better data on screen.

**Will it tank my performance?**  
The overlay is built lean. It hooks into the data the game already produces rather than duplicating work, so the hit is minimal. If you're already running the game fine, you'll keep running it fine.

**Can I tweak what shows up?**  
Yes. The Configuration section covers toggles, layout, and display options. Turn off what you don't need, keep what gives you an edge, and adjust it per session if you want.

**Does it work with my setup?**  
If the base game runs, the mod runs. It's built for Rauls Rivals Modded and stays within that scope — no dependencies on unrelated tools or external services.

**What if something breaks after a game update?**  
Game updates can shift the data the overlay reads. If readouts go dark or misbehave, check for a mod update first — that's almost always the fix.

## Disclaimer

Rauls Rivals Modded is a gameplay assistance and information overlay tool for Rauls Rivals. It surfaces live gameplay data and on-screen information to help you read matches faster and make sharper decisions. It does not overhaul, replace, or rebalance unrelated game systems — its scope is strictly assistance and information display. Use it at your own discretion: it is an unofficial mod, not endorsed by or affiliated with the game's developers or publishers, and it may break or behave unexpectedly after game updates. You are responsible for how you use it and for complying with any rules that apply to your game and community.