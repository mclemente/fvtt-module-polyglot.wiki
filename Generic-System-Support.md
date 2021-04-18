# Generic Support
This module might work with any system, but it depends entirely on its implementation of languages.  
The only thing that can't be supported without contribution is the language fonts

## System Languages
It will get the system's languages if its languages are setup as `CONFIG.SYSTEMNAME.languages` . It is case-sensitive, it won't work it it's `CONFIG.systemname.languages`. [Relevant code](https://github.com/League-of-Foundry-Developers/fvtt-module-polyglot/blob/master/polyglot.js#L43).

## Default Language
If the system has a language named Common, it'll be selected as the system's default language. Otherwise, if there's any system languages, it'll pick the first language one. [Relevant code](https://github.com/League-of-Foundry-Developers/fvtt-module-polyglot/blob/master/polyglot.js#L79-L81).

## Character Languages
If the languages are store in `actor.data.data.traits.languages.value`, with value being an array with each language, it should work flawlessly. [Relevant code](https://github.com/League-of-Foundry-Developers/fvtt-module-polyglot/blob/master/polyglot.js#L213-L221).

# Adding Support
Feel free to request support to a system, but do the following before you do:
- Check if the system already has a mechanic to add languages to characters.
- Explain how it works in-game (are they skills, like in CoC, or just a descriptive text, like in D&D 5e?). I don't know how all systems work.
- Does it already comes with languages set up? (e.g. Call of Cthulhu is supported but doesn't).
- Its default language, if any (e.g. Common, Basic).