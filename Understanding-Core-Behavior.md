This article covers features that are default behavior of Foundry VTT to avoid misunderstandings about how the module works.
## Actor Permissions
`Suggested reading: Understanding Core Behavior`

​If a player has Owner/Observer permission for a character, they will be able to read messages as that character.

`Beware of having extra characters with known languages with Owner/Observer permission, such as party-friendly NPCs or player-controlled NPC.`

![image](https://github.com/mclemente/fvtt-module-polyglot/assets/5288872/42c38d47-1a08-4cca-bdf8-b3ab231d3ae7)

## Out of Character vs In Character
If a user has an assigned actor and their actor has a token in the current scene's map, they will speak "In Character": the message's sender will be the actor.

Otherwise, the user will be speaking "Out of Character": the message's sender will be the user.

### Default Behavior
By default, Polyglot only scrambles:
- Out of Character messages sent by the GM.
- In Character messages sent by the players.

Both behaviors can be changed under the `Scramble OOC Chat Messages` setting.

