*Audience: This paragraph is intended for module and system developers that want to add more complex behavior to Polyglot. If you just want to use this addon's features, skip this paragraph.*

You can add your own set of alphabets and languages to Polyglot to a system, along with the logic to check for user languages. Doing so is simple. This paragraph will provide an example by showing an implementation of the api for a fictional game system, that contains everything you need to get started. Afterwards the code will be dissected into small parts and explained.

<details>
<summary>Full Example</summary>

```js
Hooks.once("polyglot.init", (LanguageProvider) => {
    class FictionalGameSystemLanguageProvider extends LanguageProvider {
        get originalAlphabets() {
            return {
                "common": "130% Thorass",
                "dwarvish": "120% Dethek",
                "elvish": "150% Espruar"
            };
        }
        get originalTongues() {
            return {
                "_default": "common",
                "common": "common",
                "dwarvish": "dwarvish",
                "elvish": "elvish",
                "orcish": "dwarvish"
            };
        }
        getUserLanguages(actor) {
            let known_languages = new Set();
            let literate_languages = new Set();
            for (let lang of actor.data.data.attributes.languages.value)
                known_languages.add(lang)
            return [known_languages, literate_languages];
        }
    }
    game.polyglot.api.registerModule("my-module-id", FictionalGameSystemLanguageProvider)
})
```

</details>

## Explanation of the code

```js
Hooks.once("polyglot.init", (LanguageProvider) => {
    class FictionalGameSystemLanguageProvider extends LanguageProvider {
```

After Polyglot's API has been initialized, it will fire the `polyglot.init` event. This is the signal for your module/gamesystem that it can now register itself in Polyglot. To do this you'll need to implement a Language Provider. The Hook will provide you with one Argument: The class `LanguageProvider`, which serves as base class for all language providers. To implement a Language Provider you create a subclass of `LanguageProvider`. Within that class you override functions of the base class to implement the functionality you need. No function needs to be overriden for the Language Provider to work, but you probably will need to override `originalAlphabets`, `originalTongues`and `getUserLanguages` according to the system you're trying to support.

```js
        get originalAlphabets() {
            return {
                "common": "130% Thorass",
                "dwarvish": "120% Dethek",
                "elvish": "150% Espruar"
            };
        }
        get originalTongues() {
            return {
                "_default": "common",
                "common": "common",
                "dwarvish": "dwarvish",
                "elvish": "elvish",
                "orcish": "dwarvish"
            };
        }
```

The getter `originalAlphabets` defines the font used for an alphabet, and the getter `originalTongues` defines the languages and the alphabet it uses.

```js
        getUserLanguages(actor) {
            let known_languages = new Set();
            let literate_languages = new Set();
            for (let lang of actor.data.data.attributes.languages.value)
                known_languages.add(lang)
            return [known_languages, literate_languages];
        }
```
The `getUserLanguages` method defines the logic to check for an actor's known languages. Its implementation varies from system to system due to where the languages data is set on the template structure.

- *known_languages*: The languages that are known by the actor.
- *literate_languages*: Optional variable to be used for systems where literacy isn't tied to being able to speak the language.

```js
   game.polyglot.api.registerModule("my-module-id", FictionalGameSystemLanguageProvider)
})
```

This line registers the Language Provider class that was just created with Polyglot. The paramater must be the id of the module you're writing. This id must exactly match the id specified in you manifest. As the second parameter the Language Provider class that was just created is passed in.

If you're not writing a module but a game system use `game.polyglot.api.registerSystem` instead of `game.polyglot.api.registerModule`.

## Additional capabilities of the API
In addition to the basic capabilities of the API presented in the example above, Polyglot's API offers more capabilities. To learn more about additional capabilities refer to the documentation of the Language base class in [LanguageProvider.js](../module/LanguageProvider.js).