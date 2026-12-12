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

## Conditions (join with `&`, negate with `!`)
- `rube` : Rube has joined. `rube@4` : joined and Attunement 4 or more.
- `sent:rube` : Rube is on this mission.
- `f:HasCursedCookie` : a flag is set. `done:mission-id` : a mission is finished.
- `has:nail` : you own that trinket (ids: smokebomb, chime, flute, sling, rowan, wings, locket, ioun, phoenix, owl, thread, ribbon, mask, hearth, hag, clover, bell, faces, tiara, nail, crown, rose, primrose, potion, belt, beans, unicorn, sword, jar, hat, laces, earring, compass, magpie).
- `aff:hush>=3` : bond with a character.

## Flags set so far
DryadHelped, DryadRefused, UnicornSpared, UnicornKilled, GooseTapestry, HasCursedCookie, LechugasterEaten, WildHuntSurvived, YourMemoryTraded, HushLostMemory, RubeLostMemory, NimLostMemory, GrolschLostMemory, SaskiaLostMemory.
