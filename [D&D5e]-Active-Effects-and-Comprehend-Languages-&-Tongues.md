## How To
### Prerequisite
Set up the languages for `Comprehend Languages` and/or `Tongues` in the Polyglot module settings.

![image](https://user-images.githubusercontent.com/5288872/156834069-e080ab78-d610-41b8-b890-a9f8d323ad87.png)

### Effect for Comprehend Languages
![image](https://user-images.githubusercontent.com/5288872/156835870-008716d3-11fd-4d79-a992-c2a7d2b59c89.png)

Attribute Key: `data.traits.languages.value`
Change Mode: Add
Effect Value: `comprehend languages` (or whichever name you've chosen for it in lowercase).

### Effect for Tongues
![image](https://user-images.githubusercontent.com/5288872/156835889-449511a5-64e7-4909-b499-3f82e71774f5.png)

Attribute Key: `data.traits.languages.value`
Change Mode: Add
Effect Value: `tongues` (or whichever name you've chosen for it in lowercase).

### Caveats
Text on previously sent chat messages won't be unscrambled unless the player changes characters (e.g. clicks another character they Observe/Own) or refreshes the page.

## Module Compatibility
### DAE
DAE has a `data.traits.languages.all` value, which adds all the game's languages to a character. While that works out, its effect differs from the spells' texts, since *Comprehend Languages* only let's you understand, but not speak a language, and *Tongues* let's you understand and be understood, but not read a language.

I suggest you don't use that value since it's a bit different from the spells.
![image](https://user-images.githubusercontent.com/5288872/156836314-8a0f1543-2c57-419b-901a-bed1119889c0.png)

⚠ Also, if you add the languages in the settings, you need to reload the game for them to show up on the dropdown menu because DAE only reads the game's languages at the start.

![image](https://user-images.githubusercontent.com/5288872/156836502-ee354946-75a2-43d7-bbe1-f8a3fdc11633.png)

### Dfred's Convenient Effects
Dfred's Convenient Effects has an effect for *Comprehend Languages* that uses DAE's implementation, I suggest you change it to this:

![image](https://user-images.githubusercontent.com/5288872/156836576-23a2ed95-a630-4293-94a4-fddb74366a51.png)
