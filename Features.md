# Chat
A language selection dropbox is available above the chat text box so you can select which language you want your character to speak in.

> [!Note]
> When loading a world, only the last 100 messages are scrambled to avoid making load times insane on a big chat log.

## Language Selector
![image](https://github.com/mclemente/fvtt-module-polyglot/assets/5288872/bf19a59a-9271-46cd-9403-ed58f9d58b8e)

### The Checkbox
The checkbox is a shortcut to disable the scrambling, any user who unchecks it will speak as normal.

### The Pips
The selector will show some pips with the same color as the players' colors. They mean to tell which languages are understood by which users.

Hovering over a pip will display that player's name and the names of every owned actor that understands that language.

> [!Note]
> If a player is affected by special languages, such as the Omniglot, Omniscient or Omnispeech languages, their pip will be displayed, even though they might not be able to speak said language.

# Journal
You can write text in a specific script and only players who speak that language will understand it. If they understand the language, hovering over the text will show the language's name.

> [!Warning]
> The Journal features don't work on the ProseMirror editor (the default editor). If you want to use this feature, you must change the Sheet to TinyMCE.

> [!Caution]
> **Pay attention to Journal Ownership.** The owner of a journal can scramble/unscramble the contents of a journal, so beware about granting ownership of a journal with scrambled text.

# Adding Languages
If your system doesn't have a default way to add languages to characters, you can add languages by adding items with this pattern: `Language (Foo)` for the language `Foo`. The language will then show up on the selector on the chat box.  
Remember to add the languages to the Custom Languages setting to be able to change the font it uses (you'll notice it isn't there because the name on the selector will be lowercased).