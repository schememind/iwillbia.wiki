SQLite database file **data.db** is used as game data storage.

![Iwillbia database diagram](https://i.imgur.com/C8XDFMb.png)

# Tables
## words
Column | Foreign key of | Description
--- |--- | ---
id | | Primary key
name | | Word spelling. Each word in a file is searched by this column during gameplay creation.
language_id | `languages.id` | Language of the word.
immediate_changes_id | `changes.id` | Changes that are applied to any game object (player or enemy) immediately after transformation into this word.
command_1_action_id | `actions.id` | Action that is performed when 1-st command is called
command_2_action_id | `actions.id` | Action that is performed when 2-nd command is called
command_3_action_id | `actions.id` | Action that is performed when 3-rd command is called
command_4_action_id | `actions.id` | Action that is performed when 4-th command is called
command_5_action_id | `actions.id` | Action that is performed when 5-th command is called
command_6_action_id | `actions.id` | Action that is performed when 6-th command is called
command_7_action_id | `actions.id` | Action that is performed when 7-th command is called
command_8_action_id | `actions.id` | Action that is performed when 8-th command is called
command_9_action_id | `actions.id` | Action that is performed when 9-th command is called
command_0_action_id | `actions.id` | Action that is performed when 0-th command is called
## lines
Each game object consists of one or more lines. This table contains those lines and its properties in both left and right directions of the game object.

Column | Foreign key of | Description
--- |--- | ---
id | | Primary key
word_map_id | `word_lines_map.lines_id` | Reference to mapping between lines and the word
right_text | | Text of the line when its game object is facing right
right_x_offset | | Number of leading spaces to be placed before the text of the line when its object is facing right
right_is_for_shooting | `bullets.id` to be used in future | Value `1` indicates that line is capable of shooting bullets (upon calling the appropriate command) when its object is facing right. Otherwise value `0` is used.
left_text | | Text of the line when its game object is facing left
left_x_offset | | Number of leading spaces to be placed before the text of the line when its object is facing left
left_is_for_shooting | `bullets.id` to be used in future | Value `1` indicates that line is capable of shooting bullets (upon calling the appropriate command) when its object is facing left. Otherwise value `0` is used.
y_offset | | Line number (starting from 0)
## words_lines_map
Mapping between each word and all of its lines.

Column | Foreign key of | Description
--- |--- | ---
word_id | `words.id` | Id of a word in `words` table
lines_id | | Id of a line in `lines` table
## languages
Column | Foreign key of | Description
--- |--- | ---
id | | Primary key
name | | Language name (e.g. "English")
## changes
A change is a collection of game object's attribute modifications.

_More about attributes read here_ (TODO: link to article about attributes).

Column | Foreign key of | Description
--- |--- | ---
id | | Primary key
comments | | Brief description of the change (e.g. "Decrease capacity by one")
health | | New value (either relative or absolute) of game object's "Health" attribute (e.g. -5, 10)
is_health_absolute | | Value `0` means relative, i.e. value inside `health` column would be added to current value of game object's "Health" attribute. Value `1` means absolute, i.e. value of game object's "Health" attribute would be overwritten by value inside `health` column.
x_energy | | New value (either relative or absolute) of game object's "X energy" attribute (e.g. -5, 10)
is_x_energy_absolute | | Value `0` means relative, i.e. value inside `x_energy` column would be added to current value of game object's "X energy" attribute. Value `1` means absolute, i.e. value of game object's "X energy" attribute would be overwritten by value inside `x_energy` column.
y_energy | | New value (either relative or absolute) of game object's "Y energy" attribute (e.g. -5, 10)
is_y_energy_absolute | | Value `0` means relative, i.e. value inside `y_energy` column would be added to current value of game object's "Y energy" attribute. Value `1` means absolute, i.e. value of game object's "Y energy" attribute would be overwritten by value inside `y_energy` column.
jump_power | | New value (either relative or absolute) of game object's "Jump power" attribute (e.g. -5, 10)
is_jump_power_absolute | | Value `0` means relative, i.e. value inside `jump_power` column would be added to current value of game object's "Jump power" attribute. Value `1` means absolute, i.e. value of game object's "Jump power" attribute would be overwritten by value inside `jump_power` column.
capacity | | New value (either relative or absolute) of game object's "Capacity" attribute (e.g. -5, 10)
is_capacity_absolute | | Value `0` means relative, i.e. value inside `capacity` column would be added to current value of game object's "Capacity" attribute. Value `1` means absolute, i.e. value of game object's "Capacity" attribute would be overwritten by value inside `capacity` column.
bullets | | New value (either relative or absolute) of game object's "Bullets" attribute (e.g. -5, 10)
is_bullets_absolute | | Value `0` means relative, i.e. value inside `bullets` column would be added to current value of game object's "Bullets" attribute. Value `1` means absolute, i.e. value of game object's "Bullets" attribute would be overwritten by value inside `bullets` column.
coins | | New value (either relative or absolute) of game object's "Coins" attribute (e.g. -5, 10)
is_coins_absolute | | Value `0` means relative, i.e. value inside `coins` column would be added to current value of game object's "Coins" attribute. Value `1` means absolute, i.e. value of game object's "Coins" attribute would be overwritten by value inside `coins` column.
## actions
Actions that can be performed by game objects (e.g. shoot, collect, explode, etc).

Column | Foreign key of | Description
--- |--- | ---
id | | Primary key
title | | Action title (e.g. "Shoot"). Preferably short but descriptive.
self_changes_id | `changes.id` | Changes that are applied to the game object which performs the action (e.g. when player shoots, it's "Bullets" attribute is decreased by 1)
subject_changes_id | `changes.id` | Changes that are applied to the game objects that are affected by the action (e.g. when player shoots a bullet, this bullet carries subject_changes that are applied to the game object, which this bullet collides with)
function_id | `functions.id` | Python function that is executed when the action is performed
## functions
References to Python functions located inside `functions.py` module. Python side of action execution.

_More about functions read here_ (TODO: link to article about function).

Column | Foreign key of | Description
--- |--- | ---
id | | Primary key
name | | Function name spelled precisely as in `functions.py` module
description | | Brief description of a function
## bullets (not yet implemented)
TODO
# Useful SQL queries
```sql
-- Select lines of the particular word
SELECT l.*
FROM words w, word_lines_map wl, lines l, languages lang
WHERE 1=1
AND w.id = wl.word_id
AND l.word_map_id = wl.lines_id
AND w.language_id = lang.id
AND lang.name = 'English'
AND w.name = 'sheriff'
ORDER BY l.y_offset

-- TODO: List of words using specific actions

-- TODO: List of words using specific changes

-- TODO: List of words using specific functions
```