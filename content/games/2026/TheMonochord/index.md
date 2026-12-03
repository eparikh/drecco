+++
title="The Monochord"

[extra]
team="Shela Wu"
thumbnail="thumbnail.png"
# The play screen is designed for a 1280 x 1080 frame (the richest preview needs the extra height).
iframe_container_height=763
+++

# The Monochord

A game of bridges, ratios and ringing strings for **2 to 4 players** on one screen. Pythagoras measured
harmony on the *kanōn* (the monochord): one string, divided by a movable bridge. Here the players share
one string and take turns dividing it.

The game opens as **The Monochord**, in kid-friendly mode. Switch **Kid friendly** off for the
grown-up version, **The Kanōn of Pythagoras**.

## A turn

- Click a mark on the string to preview your **bridge**, then click it again (or press **Place bridge**).
- Each bridge cuts one piece of string into two whole-number pieces. Bridges can't be moved or taken back.
- **Sacred stones** (grey diamonds) are set before each game. They split the string like bridges but
  belong to no one.

## Scoring (Classic rules)

- If your two new pieces make a **harmony**, you score at once. Rarer harmonies score more: a piece can
  split p:q only if its length divides by p + q.
  - 3 or 4 players: **2:1 octave +3**, **3:2 fifth +4**, **4:3 fourth +5**.
  - 2 players choose a harmony set: **Simple** (2:1, 3:2, 4:3), **Pythagorean** (adds 3:1, 4:1, 8:3, 9:8)
    or **Everything** (adds the thirds and sixths). The setup screen lists each harmony's points; tap a ♪
    to hear it.
- **Unison +1** for each new piece that is the same length as a piece already on the string
  (a piece of 1 is too short to ring).
- Highest total wins. A match is one game, or one game per player with the points added up.
  A tie goes to a deciding game.

## Fairness

- With 2 players, turns go in **snake order**: the first player places one bridge, then each player places
  two in a row.
- String lengths are grouped as **Apprentice**, **Adept** and **Master**, and every stone layout was
  checked by an exact solver to keep strong players within about a point of each other.

## Variant: Chords at the end (experimental, 2 players)

Nothing scores during play. When the last bridge is placed, each bridge scores if the **two pieces
touching it** are in harmony, so a later bridge can break or complete a chord right up to the final move.

## Controls

- Mouse: hover or click the string. Keyboard: click the string, then use **← →** to choose a mark,
  **Enter** to place, **Esc** to cancel.
- **Preview**: *Off* (reckon in your head), *Split*, or *Split + points*. **Kid friendly** turns on
  the full preview.
- **♪ On / Off** mutes every sound in the game, including the harmony samples in the rules.
  If you open the game in the popup window, the popup and this page stay in step (sound setting and
  the game itself).

Fonts: Cormorant Garamond and Inter (SIL Open Font License, see `fonts/`). All sounds are synthesised
in the browser.
