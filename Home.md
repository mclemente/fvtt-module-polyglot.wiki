## Features
### Chat
A language selection dropbox is available above the chat text box so you can select which language you want your character to speak in.

When loading a world, only the last 100 messages are scrambled to avoid making load times insane on a big chat log.

### Journal
You can write text in a specific script and only players who speak that language will understand it. If they understand the language, hovering over the text will show the language's name.

#### A warning about the Journal Editor
The Journal features don't work on the ProseMirror editor (the default editor). If you want to use this feature, you must change the Sheet to TinyMCE.

#### Pay attention to Journal Ownership
The owner of a journal can scramble/unscramble the contents of a journal, so beware about granting ownership of a journal with scrambled text.

## FAQ
### Item Descriptions
There are two issues with adding the scrambling to items:
- Item decriptions aren't a Core Foundry feature, it's a system-specific feature, so it would need to be implemented for each system individually.
- On most (if not all) of the systems that have item descriptions, the owner of an item can edit it, which allows them to remove the scrambling and to read the message written even if their character wouldn't be able to read it.

A workaround to this limitation is to create a journal with the description in the language you want and then link that journal in the item's description.