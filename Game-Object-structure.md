_This article provides an example of a single visual representation of a word. For a process of game object creation see article about the [editor tool](https://github.com/irrollforwardable/iwillbia/wiki/Game-Object-editor)._

Visual representation of words "sheriff" and "sheriffs" is:
```
LOOKING RIGHT:             LOOKING LEFT:
    __                                   __
   /  \                                 /  \
__/====\__                           __/====\__
  |o  o|                               |o  o|
  \ __ /                               \ __ /
   \__/   _________         _________   \__/
   /*|\__|  _______|       |_______  |__/|*\
  | ||.  |_|'                     '|_|  .|| |
   //\\                                 //\\
 _//  \\_                             _//  \\_
```
## Database tables (data side)
Detailed description of database architecture can be found [here](https://github.com/irrollforwardable/iwillbia/wiki/Database-architecture).
```
words

id    name        language_id    immediate_changes_id    command_1_action_id    command_2_action_id   command_3_action_id 
---   ----        -----------    --------------------    -------------------    -------------------   -------------------
3     'sheriff'   1              9                       4                      5                     1
4     'sheriffs'  1              9                       4                      5                     1
```
```
lines
(Line with id=12 is where bullets are shot from - pay attention to right_is_for_shooting and left_is_for_shooting values)

id    word_map_id    right_text             right_x_offset    right_is_for_shooting    left_text              left_x_offset    left_is_for_shooting    y_offset
--    -----------    ----------             --------------    ---------------------    ---------              -------------    --------------------    --------
6     2              '__'                   4                 0                        '__'                   14               0                       0
7     2              '/  \'                 3                 0                        '/  \'                 13               0                       1
8     2              '__/====\__'           0                 0                        '__/====\__'           10               0                       2
9     2              '|o  o|'               2                 0                        '|o  o|'               12               0                       3
10    2              '\ __ /'               2                 0                        '\ __ /'               12               0                       4
11    2              '\__/   _________'     3                 0                        '_________   \__/'     1                0                       5
12    2              '/*|\__|  _______|'    3                 1                        '|_______  |__/|*\'    0                1                       6
13    2              '| ||.  |_|''          2                 0                        ''|_|  .|| |'          7                0                       7
14    2              '//\\'                 3                 0                        '//\\'                 13               0                       8
15    2              '_//  \\_'             1                 0                        '_//  \\_'             11               0                       9
```
```
word_lines_map
(Both words "sheriff" (3) and "sheriffs" (4) are pointing to the same collection of lines(2))

word_id    lines_id
-------    --------
3          2
4          2
```
```
changes
(Pay attention to absolute value of bullets in change with id 9)

id    comments                                                      health    is_health_absolute    x_energy    is_x_energy_absolute    y_energy    is_y_energy_absolute    jump_power    is_jump_power_absolute    capacity    is_capacity_absolute    bullets    is_bullets_absolute    coins    is_coins_absolute
--    --------                                                      ------    ------------------    --------    --------------------    --------    --------------------    ----------    ----------------------    --------    --------------------    -------    -------------------    -----    -----------------
2     'Remove one bullet'                                           0         0                     0           0                       0           0                       0             0                         0           0                       -1         0                      0        0
3     'Decrease health by 30'                                       -30       0                     0           0                       0           0                       0             0                         0           0                       0          0                      0        0
6     'No changes (all zeros)'                                      0         0                     0           0                       0           0                       0             0                         0           0                       0          0                      0        0
7     'Decrease capacity by one (collect word to inventory)'        0         0                     0           0                       0           0                       0             0                         -1          0                       0          0                      0        0
8     'Increase capacity by one (uncollect word from inventory)'    0         0                     0           0                       0           0                       0             0                         1           0                       0          0                      0        0
9     'Set bullets as 16 and increase capacity by 4'                0         0                     0           0                       0           0                       0             0                         4           0                       16         1                      0        0
```
```
actions

id    title           self_changes_id    subject_changes_id    function_id
--    -----           ---------------    ------------------    -----------
4     'Collect'       7                  6                     4
5     'Throw away'    8                  6                     5
1     'Shoot'         2                  3                     1
```
```
functions
(Values in 'name' column precisely match Python function names inside "functions.py" module)

id    name            description
--    ----            -----------
4     'do_collect'    'Collect word to inventory'
5     'do_uncollect'  'Throw word away from inventory and place it under game object'
1     'do_shoot'      'Shoot a bullet from each "for_shooting" line of game object'
```
## Python (logic side)
Logic of functions that are assigned to actions of a game object is written in Python inside `functions.py` module:

Each function must have the following parameters:
* `game_object` - `GameObject` instance that executes an action which the function is assigned to
* `self_changes` - `Changes` instance representing collection of modifications done to game object's attributes. Game object is the one that executes an action which the function is assigned to. Referenced inside `actions.self_changes_id` column in the database.
* `subject_changes` - `Changes` instance representing collection of modifications done to game object's attributes. These changes are meant to be applied to other game objects, that are affected by executioner's action. Referenced inside `actions.subject_changes_id` column in the database.

The whole game and all its resources can be accessed via `game_object.gameplay` (as seen in `do_shoot` function below).

```python
# Function with id=4 in the 'functions' table of the database
def do_collect(game_object, self_changes, subject_changes):
    if self_changes.can_apply_capacity_change_to_object(game_object):
        game_object.collect_word_under()
        game_object.apply_changes(self_changes)
```

```python
# Function with id=5 in the 'functions' table of the database
def do_uncollect(game_object, self_changes, subject_changes):
    if self_changes.can_apply_capacity_change_to_object(game_object):
        game_object.drop_word_from_inventory()
        game_object.apply_changes(self_changes)
```

```python
# Function with id=1 in the 'functions' table of the database
def do_shoot(game_object, self_changes, subject_changes):
    for line in game_object.lines:
        if line.directional_line.is_for_shooting[game_object.direction]:
            if self_changes.can_apply_bullets_change_to_object(game_object):
                bullet = game_object.gameplay.bullets_pool.fetch_single_available()
                if bullet:
                    bullet.start_shot(shooting_line=line, subject_changes=subject_changes)
                    game_object.apply_changes(self_changes)
```