## Generic System

If your system isn't supported (your Language Provider will be named "Generic"), you can add languages by adding items with this pattern: `Language (Foo)` for the language `Foo`. The language will then show up on the selector on the chat box.  
Remember to add the languages to the Custom Languages setting to be able to change its alphabet (you'll notice it isn't there because the name on the selector will be lowercased).

## Chat

A language selection dropbox is available above the chat text box so you can select which language you want your character to speak in.  
When loading a world, only the last 100 messages are scrambled to avoid making load times insane on a big chat log.

## Polyglot and FVTT Behavior

-   **Actor Permissions:** If a player has Owner/Observer permission for a character, they will be able to read messages as that character ([example gif](https://media.discordapp.net/attachments/542495303929036824/737807675290550324/chat.gif)). If a player has Owner permission on a journal, they will be able to toggle the languages on the journal.
-   **Out of Character vs In Character:** By default, Polyglot only activates on in-character messages, which can be changed on a setting.

## Journal

You can write text in a specific script and only players who speak that language will understand it. By hovering the text they can see what language the text is written.  
The owner of a journal and the GM can scramble/unscramble the text in their screen to see how it looks.

## Item Descriptions

Item descriptions are not supported by Polyglot because they are implemented differently on each system. Also, on systems where it has a Journal editor, its owner would be able to remove the translation, which might have voided the entire point of putting text they can't read.