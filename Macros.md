If you want to send a message using Polyglot, here's a few things you need to pay attention:

## ChatMessage
The message needs to be sent In Character, so it has to be of the type `CONST.CHAT_MESSAGE_TYPES.IC`. It can also be OOC or WHISPER if you toggled the Scramble OOC Chat Messages setting.  
You can append a `lang` key into the object parameter of the ChatMessage.create() function to make a message to be spoken in that language. The value can be either the key or the value of the of language (e.g. If you have a language set as `"dwarf": "Dwarvish"`, you can send either of them).

### Example
```js
ChatMessage.create({
	speaker:game.user,
	content : "Hello Hello",
	type: CONST.CHAT_MESSAGE_TYPES.IC,
	lang: "dwarf" //or "Dwarvish"
},{chatBubble : false})
```

## canvas.hud.bubbles.say()
If you want tokens to speak without sending chat messages (e.g. you're using the NPC Chatter module), you need to send a `language` key as part of the emote parameter (same rule as the ChatMessage macro applies).

### Examples
```js
async function foo(options={}) {
	//...other logic here
	const emote = Object.keys(options).length ? {emote: options} : false;
	await canvas.hud.bubbles.say(token, "test", emote);
}
foo({language: "dwarvish"});
```
Or this in case you aren't using emotes at all.

```js
await canvas.hud.bubbles.say(token, "test", {emote: {language: "dwarvish"}});
```