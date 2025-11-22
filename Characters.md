The Character creator let's you create, import, and save various characters. There are five configuration sections, each outlined below.

## Placeholders
Most sections allow for placeholders. Placeholders are dynamic values that are mapped to a specific sequence. Below is a list of currently supported placeholders.

* {character} - Character display name
* {{character}}
* {chara}
* {{chara}}
* {user} - User display name
* {{user}}
* {usr}
* {{usr}}

## Character Tab
The character tab is the main configuration for your character. As of version 1.1.2 there are three configuration fields. `Character ID` `Display Name` and `Persona`.

* **Character ID:** This is a unique name for the character.
* **Character Display Name:** The name that is displayed in chat.
* **Persona:** The character's description and background.

It is very important to understand your system's limitations. Every model and system has a limit to how many tokens it can process. A token is the fundamental units of text that AI models process. If you use too many tokens the chat or story won't progress. If you use too little, the AI may diverge or have a lack of understanding.
Make sure you use under 50% of your available context. By default, models are configured with a max context size of `4096`. Be sure your character's background story doesn't exceed 50% of your max context size. For more information and help read the [Context Size Guide]().

### Importing / Exporting
You can use an existing character by importing the card. A character card is a `png` file which contains metadata for the character fields. CCA supports both SillyTavern and BackyardAI character cards. You can also export your character card and share with others. However, CCA exported cards only work on CCA. They are incompatible with SillyTavern and BackyardAI.

## Lorebook Tab
The lorebook tab is where you add dynamic context to the chat. This context is typically "lore" for the story or chat. A model may have a hard time understanding the scene of the story. For example, it may not have a good understanding of how "Magic" works.

Each lore item requires a `key` which is the string sequence that acts as the trigger. The `value` is the information for the lore. For our previous example for magic, the key would be "magic". The value would be information regarding to how magic works. "Magic only works by saying out loud the proper incantation."

## User Tab
The user tab is where you configure your own persona. It has the same fields as character. If you made a user template you can select it from the drop-down box.

* **User Display Name:** Your name that is displayed in chat.
* **User Persona:** Your description and background.

#### Importing / Exporting
Just like with the character, you can export and import users. The same restrictions apply.

## Chat Tab
The chat tab is where you can set the scene for the chat. You can configure the assistant's first message and the chat scenario.

* **First Message:** Have the character start the chat with a specific message.
* **Chat Scenario:** Set the scene for the chat.

## Model Tab
The model tab is experimental. It is recommended to configure model settings the `Models/Backend` page.