# Sojourn: scene lines and conditions (cheat sheet)

Scenes live in the `scene_start` and `scene_done` cells of missions.csv. Separate lines with ` || `.

## Lines
- `* narration` : no speaker.
- `hush: text` : a companion speaks (mc, hush, rube, nim, grolsch, saskia).
- `Old Lady: text` : any other name is an NPC.
- `sent: text` : the first character on the mission. `other: text` : a random party member who is not on the mission.
- `[condition] line` : the line only plays if the condition is true. Works on any line, including choices and commands.
- `CHOICE: prompt >> [condition] option :: label >> option :: label` : the player picks; `#label` lines are jump targets.
- `#label` : a jump target. `@goto label` jumps. `@end` ends the scene. `@abort` ends the scene and cancels the mission with no reward.
- Text tokens: `{mc}` your callsign, `{who}` the characters on the mission, `{lead}` the first of them, `{other}` the random bystander.

## Commands
`@aff hush 1` (bond; also `sent`, `all`) · `@flag Name` · `@clear Name` · `@glam 100` · `@xp 100` (the mission party; `@xp 100 all` for everyone) · `@trinket id` · `@take id` · `@done` (marks a once-only mission finished).

- Only in a quest's opening scene, before it is paid: `@effort +20`, `@effort +50%`, `@effort =0`, the same with `@exp` and `@radiance`, and `@threat Volley` (adds a threat). An `@effort` increase always adds the same amount of XP by itself, so `@exp` is only needed for decreases or an extra bonus. An added threat works out its extra effort and adds that much to both effort and XP. Effort and XP are fixed when the mission is sent, and all of these changes apply on top of those numbers.
- Choices and rewards in an opening scene are remembered while the quest is unfinished, so cancelling and sending it again can't collect them twice.
- `ASK mc: text` asks for the callsign.

## Conditions (join with `&`, negate with `!`)
- `rube` : Rube has joined. `rube@4` : joined and level 4 or more.
- `talent:mass levitation` : someone in the party has learned that talent (its name in the game). Join it with `sent:rube` when the owner must be on the mission.
- `sent:rube` : Rube is on this mission.
- `f:HasCursedCookie` : a flag is set. `done:mission-id` : a mission is finished.
- `has:nail` : you own that trinket (ids: smokebomb, chime, flute, sling, rowan, wings, locket, ioun, phoenix, owl, thread, ribbon, mask, hearth, hag, clover, bell, faces, tiara, nail, crown, rose, primrose, potion, belt, beans, unicorn, sword, jar, hat, laces, earring, compass, magpie, lantern).
- `aff:hush>=3` : bond with a character.
- `cp<3` : how many checkpoints are done (also `cp>=2`, `cp=4`). The Saskia and Grolsch checkpoint is the third.
- `beat:watchfulsentries` : this mission had that threat and the party countered it for everyone sent (threat name in lowercase, no spaces). `!beat:...` means at least one person was left unprotected.

## Flags set so far
DryadHelped, DryadRefused, StagSpiritFreed, SoulmatesRevealed (not set by anything yet), UnicornSpared, UnicornKilled, GooseTapestry, HasCursedCookie, LechugasterEaten, WildHuntSurvived, YourMemoryTraded, HushLostMemory, RubeLostMemory, NimLostMemory, GrolschLostMemory, SaskiaLostMemory, Ambushed, JoinedBattle, FoughtSurvivors, LeftThem, RubeNimDied, ToldRubeNim, KeptRubeNimSecret, GnomeRefused, GnomeBurned, ShamanSpiritAbsorbed, DoubledBack, BansheeRitual, WaystoneRepaired, BattlefieldConsecrated, CarriedRubesBooks.

## Mission columns worth knowing
- `path` : the path number (1 to 13). Path quests are always on the board, one per path, in order of `level_min`.
- `max_cp` : the quest is lost once more than this many checkpoints are done.
- `requires_sent` : people who must be sent together, e.g. `hush|mc`. The mission can't be sent until they are all chosen.
- `requires_flag` : every listed condition must hold for the mission to appear, e.g. `aff:hush>=2|cp<3`.
- `forced` : yes means it can't be cancelled and doesn't expire, like the Wild Hunt.
- Threat `Darkness` only appears when a mission lists it. The Everburning Lantern counters it.
