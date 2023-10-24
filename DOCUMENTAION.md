# Documentation for release 0.8.5
Here, you will find documentation about the Foundry system for Dungeons & Dwarves, with all the features and explanations of functions.

## Character Sheet

In this section, you will find functions of the separate parts of the character sheet and a list of functions or automatizations that you should know when using the system. 

### Character Sheet features and functions
The player character sheet is mostly dependent on player or GM input, but it has several functions, and features that simplify or automate a few of the core rules of Dungeons & Dwarves. Here you can find a list of all the functions, with an explanation if needed.

- **Class Type**
  - The class type will be explained when discussing the Main Panel.
  - Its function is partially informative with a type of class based on the rules.
  - It also functions as input for several QoL automatizations such as the speed of the character, the maximum value of HP and mana dice and the type.
- **Speed 🏃**
  - Speed in Dungeons & Dwarves has two values, one classic in feet, and the second one in seconds. The second value is not special it is just another QoL thing that makes Dungeons & Dwarves different from 5E. You can find more about it in the rulebook.
  -  The speed is automatically selected after you select Class Type on the main panel.
- **Max HP and Mana dice 🎲**
  - The maximum value of mana and Hit Point dice show the maximum number of hit dice the character has.
  - The maximum is derived automatically from the level of the character.
  - If the class type of the character does not support mana, the maximum of the mana hit dice will be automatically set to zero.
- **HP and Mana dice type 🎲**
  - HP and mana dice have a specific type. You can find more about it in the rulebook.
  - This type is based on the class type, and it is automatically selected with the class type.
  - If the class type of the character does not support mana, it will automatically be set to none.
- **Amour Class 🛡️**
 - Armour class is one of the main stats of Dungeons & Dwarves, it tells you if you hit an enemy or on the contrary. You can find more about it in the rulebook.
 - In this system, the AC is calculated automatically based on the **AC of equipped armour**, **AC bonus**, and **dexterity modifier**.
- **XP Milestone**
  - After the XP value, you can find the XP milestone, which signifies the number of XP characters needed to get for advancement to the next level.
  - The milestone automatically changes to the next with the change of the level value.
- **Proficiencies**
  - Proficiencies have several parts to it. Proficient ability selector, proficiency bonus, and AC bonus. More about proficiencies and main abilities can be found in the rulebook.
  - With a proficiency selector, the player or GM can select in which ability is the character proficient.
  - Proficiency bonus, is a bonus which counts towards the proficient ability. If an ability is selected in the proficiency selector, the proficiency bonus will be automatically added to the ability. **Warning‼️** The value of the selected ability will not be changed, but the modifier will change as if the value corresponds to ability value + proficiency bonus.
  - AC bonus will be automatically added to the AC of the character if filled.
- **Rolls**
  - This system has several rollable items.
  - **Ability Modifiers**
    - If you click on the ability modifier, it will automatically roll 1d20 + ability modifier (Ability roll)
  - **HP and Mana dice**
    - If the character uses hit dice (HP or mana) on short rest. The player can roll the dice (HP or Mana) based on the dice type if he clicks on the title (HP Dice or Mana Dice)
  - **Weapon, Itemsm Skills and Magic**
    - If a weapon, skill or spell has a damage roll or an item has an effect it can be rolled by clicking on the item picture in the inventory.
- **Adding number**
  - In almost all number fields on the  character sheet you can add and subtract numbers to current values just by writting +(number) or -(number).
  - Also works on quantity of items, and ammo count.
- **Item Counter**
  - On the right side above the inventory you can see how many items are in your inventory (not counting equipped items).
  - If the number exceeds your inventory size the counter will warn you about it.
- **Inventory size**
  - Above the inventory, there is a selector for inventory size. This selector does not limit the number of items you can physically put in the inventory but changes the limit on the Item counter.
 
### Main bar
![PC sheet main bar](https://github.com/slimak55/dungeons_and_dwarves/blob/main/doc_img/Foundry_Virtual_Tabletop_FR8GopWZbM.png)

On the main bar, there are several essential pieces of information. Apart from the image and name, you can find a character's Race, Class Type, Class, XP, and Level.
At first sight, it can seem there are no places for your input however, they are just hidden for the looks.

![Hidden Race Input](https://github.com/slimak55/dungeons_and_dwarves/blob/main/doc_img/Foundry_Virtual_Tabletop_cvDnKElFZf.png)

#### Race
Race is text input for the race of the character. It does not have a restriction. More information about race can be found in the Rulebook on page 7.

#### Class Type
Class Type is a significant part of the character sheet. It ties to several primary functions of the system and needs to be selected for the sheet to work properly. More information about class types can be found in the Rulebook on page 8.
The class type determines and changes automatically the speed of the character, max mana, and HP dice and dice types.

![Class Type](https://github.com/slimak55/dungeons_and_dwarves/blob/main/doc_img/Foundry_Virtual_Tabletop_Ws0NYpxMFh.png)

#### Class
Class is a text input field located under the Class Type. More information about classes can be found in the Rulebook on page 8.

![Class Input](https://github.com/slimak55/dungeons_and_dwarves/blob/main/doc_img/Foundry_Virtual_Tabletop_nxP8XdH6PX.png)

#### XP
XP is separated into two parts, the first part consists of the text field for the current XP value. The second part consists of XP needed for advancement to the next level.

#### Level
Level is a text input field for a level number of the character.

### Ability Panel
The ability panel consists of five smaller panels each including the name of the ability, value and modifier.
The modifier is automatically calculated after inputting the value into the circular input, and if the proficiency is checked in, it will be automatically added to the modifier too.

![Ability bar](https://github.com/slimak55/dungeons_and_dwarves/blob/main/doc_img/Foundry_Virtual_Tabletop_uK1ozGeiDu.png)

### Secondary Panel

The secondary panel shows bonuses and other information required for the character creation. 
The left side of the panel is the proficiency side, It consists of a proficiency bonus, armour class bonus, and selector for proficient ability. The right side of the panel consists of HP and Mana dice (Input fields), dice types, a checkbox for the dying state, and an exhaust input field.
More information about proficiency, and armour bonus can be found in the Rulebook on page 16, HP dice on page 13, Mana dice on page 14, dying state on page 12, and exhaust on page 40.

![Secondary Panel](https://github.com/slimak55/dungeons_and_dwarves/blob/main/doc_img/Foundry_Virtual_Tabletop_hh4nUPVjKq.png)

### Right panel (Main Stats Panel)
The right panel includes the Armour Class, Hit Points, Mana, and Speed.
Armour class is automatically calculated based on the Armour Class of the Armor, Dexterity modifier and Armour class bonus, and it is located in the shield. 
The speed is automatically calculated based on class type.
The Hit Points include two input fields. One is visible for the current value, and one is visible only after a hover for maximum value, and the same goes for the mana.

![Main Stat Panel](https://github.com/slimak55/dungeons_and_dwarves/blob/main/doc_img/Foundry_Virtual_Tabletop_ETQwwZ1N3x.png)

### Left panel (Money Panel)
This panel includes all currencies and fields for inputting them. All of the fields are only visible after hover.

![Money Panel](https://github.com/slimak55/dungeons_and_dwarves/blob/main/doc_img/Foundry_Virtual_Tabletop_xEmgGy4Pl2.png)

### Lower part of the character sheet
The lower part of the character sheet consists of four tabs. The Main two tabs are Skills/Spells and Gear & Inventory.

#### Skills/Magic
This is the tab where all of the known skills and magic will be shown.
The tab shows several information about the skills/ spells. They are Name, Damage, Modifier, Range, AoE, Damage Type, Mana/Cooldown, Skill/ Spell Type and Controls.
The controls include the edit button and delete button.

![Skill Tab](https://github.com/slimak55/dungeons_and_dwarves/blob/main/doc_img/Foundry_Virtual_Tabletop_g3a48HmTZ8.png)

#### Gear & Inventory
This tab includes inventory, equipped weapons, and armour.
The tab shows several main pieces of information about the equipped weapons. They are Name, Damage, Modifier, Range, Damage Type, Ammo, and Controls.

The tab also shows several main pieces of information about the equipped armour. They are Name, AC, Armour Type, and Controls.

The inventory panel shows the size of the backpack and the number of items in inventory with a warning about the inventory being full. They are Name, Type, Quantity, Cost, Rarity and Controls.

The controls on this panel include the equip, edit and delete buttons.

![Gear Tab](https://github.com/slimak55/dungeons_and_dwarves/blob/main/doc_img/Foundry_Virtual_Tabletop_Nw7pLYUL9T.png)

#### Biography tab
The Biography tab includes just two Rich Text boxes for the appearance and biography of the character,

![Bio Tab](https://github.com/slimak55/dungeons_and_dwarves/blob/main/doc_img/Foundry_Virtual_Tabletop_wMGrAWkhox.png)

#### Notes Tab
The Notes tab includes only one Rich text box for player notes.

![Notes tab](https://github.com/slimak55/dungeons_and_dwarves/blob/main/doc_img/Foundry_Virtual_Tabletop_CRDW76sz1L.png)