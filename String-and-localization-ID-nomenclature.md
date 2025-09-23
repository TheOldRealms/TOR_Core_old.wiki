# ID nomenclature

General ID format :

`(str_)tor_(culture_)context_(sub-context_)(sub-context2_)(etc...)(_p)`

* The leading `str_` is added to denote a localization ID corresponding to the string's ID. (See [here](https://github.com/TheOldRealms/TOR_Core/wiki/_new#xml-string-definitions) for the difference)

String ID :

Eg. `tor_empire_prestigeNoble_wrongCulture`
* All IDs begin with `tor_`.
* If a string is culturally relevant or expected to have cultural differences, include it.
> * Cultures are generally a 2 letter abbreviation, eg. dw(dawi), vc(vampire counts), we(wood elves), etc... ('Empire' is generally a hold over from previous strings and whether it is shortened like the rest is to be seen.)
* Context for the string is added, each piece of context is separated by an underscore.
> * The goal is readability and comprehension; composite words can be used for the context as long as they are clear.
> * The context can also be broken into individual words, eg. `str_tor_religion_cult_name_cult_of_sigmar`.
* `_p` is appended to the end to indicate that a string is used for a player option, npc text therefore lacks it.

&nbsp;

Variations :

You will find certain string IDs that contain a period, eg. `string id="career_choicegroup1_name.Necrarch"`.
* What follows the period denotes a string variation.
* Variations are generally limited - in native they are mainly used to store tag-based variants which TOR doesn't particularly implement (as of writing, late 2025). See the [dialog documentation](https://docs.bannerlordmodding.lt/modding/dialogs/) for an example.
* Localization IDs do not contain the period. (It would probably be fine if they did and would possibly simplify later work.)
* Technical details :
> * Each string ID serves as a key in the _gameTexts dictionary. The associated value is a List that contains a list of variations of the string.
> * The ID containing no variant, eg. "tor_empire_prestigeNoble_hubIntroRepeat" (contains no `.`), is the default text for that id.
> * Additional variations are appended to the list and can be located by calling FindText(id, variant id).


&nbsp;

***

# General Context

### Bannerlord strings
Strings (pieces of text) are what Bannerlord displays to the player and they have a specific format which supports localization to other languages - see [the community documentation](https://docs.bannerlordmodding.lt/modding/localization/) for in-depth details.

&nbsp;

Strings follow this format : "{=localization ID}Displayed Text"

eg. `"{=str_tor_treesymbol_title_kithbandsymbol}Kithband Symbol"`
* The outer quotation marks are a syntax requirement and indicate that the contents is a string.
* `{=` is detected by the game at the start of the string to indicate where a localization ID beings - the ID is everything between the equals sign and the ([first*](https://github.com/TheOldRealms/TOR_Core/wiki/_new#text-variables)) closing brace `}`
* The remaining text after the closing brace is used by the game as the text to display to the player, or stored internally for keeping track of things, eg. ExplainedNumbers (used to display breakdowns for things like income, health, etc) or [TextVariables](https://github.com/TheOldRealms/TOR_Core/wiki/_new#text-variables).

A string is stored by the game in a [TextObject](https://github.com/TheOldRealms/TOR_Core/wiki/_new#textobjects) which stores the string, keeps track of the localization ID, contains values for text variables, etc...

&nbsp;

***

### Defining or loading strings
Bannerlord has 2 main ways for loading a mod's strings :
* code-based : a string is defined in a .dll, eg. `new TextObject("Vampire Nighttime bonus")` - note the lack of a localization ID, this text will always display in english regardless of a player's language vs. `new TextObject("{=caster_agent_cooldown_str}On cooldown")` which supports localization.

* xml-based : files containing strings are loaded by the game with the module and a mod will fetch its strings with a string ID, eg. `GameTexts.FindText("tor_empire_prestigeNoble_hubIntroRepeat")`

&nbsp;

#### For TOR, the latter is preferred because it exposes the text to non-coders allowing more autonomy in writing and editing.

&nbsp;

***

### XML string definitions
Within an xml file, eg. tor_strings.xml, there is the following syntax to note :

Comments :
* eg. `<!-- Comment Text -->`, the outside symbols indicate a comment and their contents is ignored by the game when reading the file

Strings :
* format : `<string id="fetching ID" text="{=localization ID}Displayed Text" />`
* eg, `<string id="tor_empire_prestigeNoble_hubIntroRepeat" text="{=str_tor_empire_prestigeNoble_hubIntroRepeat}Is there something else what I can do for you?" />`
* 'string' tells the game what it is about to read
* the fetching ID is used in code to find and store the actual string
* 'text' contains both the localization ID and the english display text (game assumes english by default) and must respect the string format explained previously

&nbsp;

***

### Text Variables
A string can contain variables that are context dependent which are set in code before the text is displayed

Eg. "{=inky_overturned_cart_after_Lift_Medicine_3_str}You tell the **{inky_Profession}** that he shouldn't be so modest. He is clearly a man of some means and can easily spare **{inky_RewardText}** as compensation for the assistance."

* {inky_Profession} and {inky_RewardText} are both text variables which are determined and replaced prior to display
* Note the pairs of braces, {=localization ID} is the first pair, but each pair after that defines a new [text variable](https://github.com/TheOldRealms/TOR_Core/wiki/_new#text-variables) that can be replaced with a variety of values : whole numbers, decimals, strings, etc...

&nbsp;

In the extreme circumstance, a string can be entirely composed of variables.

Eg. "{=str_tor_empire_prestige_noble}{SHORTTITLE}{FIRSTNAME} {LASTNAME}{TITLE}"
* If a variable is not set before display, it is omitted. If only FIRSTNAME="george" is assigned to this hero, in-game their name will show as "george " (without the quotation marks) - note the trailing space, set variables replace {variable name}, the rest of the text is interpreted literally.
* If a variable is a string, it must have its _own_ associated localization ID so that the replacement text can also be translated, eg. `"{=str_tor_empire_prestigeNoble_firstname}Berthold"`.


&nbsp;

### TextObjects
An internal structure used by the game to hold strings and allow various manipulations.

When strings are loaded into memory, Bannerlord will determine if the display language is english. If it's not, the language-appropriate replacement string is located via the localization ID within all xmls that are defined as applicable to the language.

All localized strings are stored in the _gameTextDictionary<string localizationId, LocalizedText<string languageId, string translatedText>>.
In an xml containing translated strings, we would find the localizationID and the translatedText, eg. `<string id="str_tor_clan_looters" text="Bandidos"/>`.

When a string is read from xml, CacheTokens is called which will fetch the language-specific translation from _gameTextDictionary for the current display language and replace the default text with its equivalent. A TextObject is therefore storing `{=localization ID}Translated Text`.

&nbsp;

***

### Variables - setting and storing
MBTextManager.TextContext.SetTextVariable is used internally to assign a value for a TextVariable which is stored in an associated dictionary.

When a TextObject has .SetTextVariable called on it, the attribute dictionary attached to the object will have an entry added with the variable name as the key, and the assigned value as the... well... value.
If no context is provided, eg. calling MBTextManager.SetTextVariable, then the variable and its value is added to the TextProcessingContext _variables dictionary which therefore serves as a sort of global variable storage.

When a TextObject is being readied for display, the game will first check the objects local dictionary for a value to assign to each variable in the string. If no value is present for a variable, the global dictionary is checked next. If both dictionaries contain no value to assign, the {variable} piece of the string is omitted for each variable lacking a value.