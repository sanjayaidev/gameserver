# Episode Maker — Setup Guide

## What changed

**New files:**
- `CharacterRoster.gd` — autoload. Registry of castable characters (key → `.tscn` path).
- `SceneManager.gd` — autoload. Loads/swaps "set" scenes and spawns/despawns/repositions cast.
- `VoiceService.gd` — autoload. Free TTS via Google Translate's public endpoint, no API key.
- `EpisodeDirector.gd` — new director. Generates a full multi-scene episode, one scene per AI call.

**Modified files** (drop-in replacements for your existing ones):
- `CommandReader.gd` — adds `SCENE:`, `SET:`, `CAST:`, `CUT`, and `say "..."` parsing.
- `CommandExecutor.gd` — executes the new directives and the `say` action.
- `CharacterController.gd` — adds `say_line(text, emotion)`, which speaks + waits for the audio.

**Untouched:** `GameDirector.gd`, `PromptUI.gd`, `AIRunner.gd`, cameras, `GameStateCollector.gd` (only had a method *added*, nothing removed) — your old one-shot/live-loop mode still works exactly as before.

## 1. Register the new autoloads

Project Settings → Autoload, add (order matters — roster/scene manager before director):

```
CharacterRoster   -> res://CharacterRoster.gd
SceneManager      -> res://SceneManager.gd
VoiceService      -> res://VoiceService.gd
AIRunner          -> res://AIRunner.gd   (already there)
```

## 2. Register your characters and sets

`CharacterRoster.gd`'s `_register_defaults()` is empty on purpose — fill it in (or call
`CharacterRoster.register()` from your own project bootstrap script):

```gdscript
func _register_defaults() -> void:
    register("hero", "res://characters/hero.tscn", "hero")
    register("rage", "res://characters/rage.tscn", "barbarian")
    register("king", "res://characters/king.tscn", "knight")
    register("skeleton_warrior", "res://characters/skeleton.tscn", "skeleton_warrior")
```

Sets are optional/informational (register them so the AI knows what's available):

```gdscript
# anywhere at startup, e.g. your main scene's _ready()
SceneManager.register_set("village_square", "res://scenes/sets/village_square.tscn")
SceneManager.register_set("throne_room", "res://scenes/sets/throne_room.tscn")
```

## 3. Scene-change modes — both are supported simultaneously

- **Persistent scene** (no dedicated set root, or `SET: none`): characters just spawn/move/despawn
  in whatever's already loaded — same as your original single-scene setup.
- **Full set swap**: add a `Node3D` to the group **`set_root`** in your main scene (this is where
  set `.tscn` files get instantiated). When the AI writes `SET: res://scenes/sets/throne_room.tscn`,
  `SceneManager` frees the old set and instances the new one under that node. Your `CircleMarkers`
  node should live *inside* each set scene so markers change with the set.

If no `set_root` group node exists, `SET:` lines are simply ignored with a warning and everything
stays in persistent-scene mode — nothing breaks either way.

## 4. Voice

`VoiceService` needs no key/setup — it hits Google Translate's public TTS endpoint and caches
`.mp3` results under `user://tts_cache/`. Caveats (also noted in the file):
- Unofficial endpoint — no uptime guarantee, can rate-limit. Fine for prototyping.
- Godot 4.x required (`AudioStreamMP3` built-in).
- If `VoiceService` isn't present, `say_line()` degrades gracefully to a timed text-only pause.

Each speaking character gets an `AudioStreamPlayer3D` named `VoicePlayer` auto-created as a child
the first time they speak.

## 5. Running an episode

Add an `EpisodeDirector` node anywhere in your scene (or autoload it) and wire it up like
`GameDirector`:

```gdscript
@onready var episode_director: EpisodeDirector = $EpisodeDirector

func _on_make_episode_pressed() -> void:
    episode_director.run_episode(
        "Hero confronts Rage in the village square over a stolen sword, " +
        "they fight, Hero wins, then they both go before the King in the " +
        "throne room where Rage apologizes and is forgiven.",
        6  # max scenes
    )
```

Useful signals for a UI (same shape as `GameDirector`'s, so `PromptUI.gd` can be extended the
same way it already listens to `GameDirector`):
`episode_started`, `scene_generation_started(n)`, `scene_script_ready(text, n)`,
`scene_playback_started(n)`, `scene_playback_finished(n)`, `episode_finished(reason)`.

## 6. Script format reference

```
SCENE: village_square
SET: res://scenes/sets/village_square.tscn
CAST: Hero=res://characters/hero.tscn@p1, Rage=res://characters/rage.tscn@p4

Hero: face Rage
Hero: say "You shouldn't have come back." neutral
CamScene: shot closeup Hero
Rage: say "I had no choice." sad
Hero: attack Rage melee
CamScene: shake 0.4 0.3

CUT

SCENE: throne_room
SET: res://scenes/sets/throne_room.tscn
CAST: Hero@p1, King=res://characters/king.tscn@p2

King: say "Well done, champion." happy
CamScene: shot wide King
```

- `CAST:` entries: `Name=path@marker` (spawn), `Name@marker` (reuse + reposition), `Name` (reuse
  as-is). Reconciliation is automatic — any director-spawned character missing from a new `CAST:`
  line is despawned; anyone still listed is kept.
- `CUT` is an optional hard despawn-everyone — useful for episode endings. Normal scene-to-scene
  transitions don't need it; `CAST:` reconciliation handles it.
- Everything from the original DSL (`move`, `face`, `play`, `attack`, camera commands, `wait`)
  still works unchanged, inside or outside episode mode.

## Known follow-ups (not done yet, flagging so nothing's assumed silently)

- `PromptUI.gd` still only talks to `GameDirector` — wire a second mode/button to
  `EpisodeDirector.run_episode()` when you're ready for a UI (happy to do this next).
- No lip-sync — `say_line()` plays audio and shows a bubble, but doesn't drive a talk animation.
  Could hook a "talk" animation state keyed off `dialogue_line_started/finished` signals.
- `SceneManager`'s `apply_cast()` assumes markers already exist in the newly loaded set (i.e. your
  `CircleMarkers` node inside each set `.tscn` has run its `_ready()` before `CAST:` executes —
  `_execute_scene_directive` waits one frame after `SET:`/`CAST:`, which should cover it, but test
  with your actual set scenes).
