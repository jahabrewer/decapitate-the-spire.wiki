# Action space
The action space is kind of a mess, but it's sufficient. `ActionGenerator` is a good starting point for understanding, and might be enough for what you want to do.

More formally, the action space is two dimensions of integers with fixed ranges. The sizes of the dimensions are defined in code by:

```python
MAX_HAND_SIZE = 10
MAX_POTION_SLOTS = 5
MAX_NUM_MONSTERS_IN_GROUP = 5

ACTION_0_LEN = 1 + MAX_HAND_SIZE + 2 * MAX_POTION_SLOTS
ACTION_1_LEN = 1 + MAX_NUM_MONSTERS_IN_GROUP
```

I designed the action space with combat in mind. I later stuffed in actions for other use cases (e.g., events, card choice, etc.). Combat has by far the largest action space, so all the other cases fit easily.

Here's a more complete description of the action space in combat:

### Dimension 0

Coordinate | Description
---------- | -----------
0 | End turn
1 - 10 | Play card in hand at index (coordinate - 1)
11 - 15 | Use potion at index (coordinate - 11)
16 - 20 | Discard potion at index (coordinate - 16)

### Dimension 1

Coordinate | Description
---------- | -----------
0 - 4 | Target monster at index (coordinate)
5 | No target

For example, the action `(4, 0)` means to play the card in hand at index 3 against the monster at index 0 (e.g., Strike). Action `(1, 5)` means to play the card in hand at index 0 with no target (e.g., Defend, All Out Attack). Action `(20, 5)` means to discard the potion at index 4.

You'll see that the combat-centric thinking is pervasive in action handling. `ActionDispatcher`, which pipes action coordinates to the more understandable `PlayerRequest` interface, still uses combat terms to describe the first coordinate (e.g., `handle_play_card_action`).

Of course, these combat-centric meanings don't translate well to things like acting at a campfire. I won't go through all the use cases here, but you can find how each `PlayerRequest` interprets actions by reading them. For the example of a campfire, you would look at `CampfireRequest`.

## Masking
The game can tell you which actions are valid. When you play the game with the console driver (i.e., `python3 -m decapitate_the_spire`), the table of booleans is the action mask. The console driver only shows rows up to the last row with a `True`. This saves lots of useless lines of `False False False ...` because the top end of the action space is rarely used.

Each `PlayerRequest` knows how to generate its own mask.
