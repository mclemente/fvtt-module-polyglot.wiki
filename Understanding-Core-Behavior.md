This section instends to covers features that are default behavior of Foundry VTT to avoid misunderstandings about how the module works.

# Actor Selection
![image](https://github.com/mclemente/fvtt-module-polyglot/assets/5288872/5fe2136c-a336-4ffc-a6e1-1e5bca72985c)

If a user has an assigned actor, they will:
- Read messages as the assigned actor if no canvas is present or no owned token is selected.
- Write messages as the assigned actor if its token is present.
- Write messages as themselves if no owned token is present.

# Actor Ownership

​If a user has Owner or Observer ownership of an actor, they will:
- Read and write messages as the actor if its token is selected.

That means, beware of granting Owner/Observer ownership of party-friendly NPCs with known languages the players aren't meant to understand.

# Default Polyglot Behavior
By default, Polyglot only scrambles:
- Out of Character messages sent by the GM.
- In Character messages sent by the players.

Both of these can be changed under the `Scramble OOC Chat Messages` setting.
