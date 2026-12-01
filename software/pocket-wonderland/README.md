<p align="center"><img src="pocket-wonderland.png" alt="Pocket Wonderland: Alice falls down a checkered rabbit hole with cards, teacups and potions, the White Rabbit ahead of her and the Cheshire Cat watching" width="100%"></p>

# Pocket Wonderland

A phone-first puzzle game built on the art of *Alice in AI Land*: fifteen
stages told as one story, characters who talk and move, and an editor for
rooms of your own. It is one self-contained HTML file. Open it in any
browser, on a desktop or a phone, online or off.

```
software/pocket-wonderland/
  PocketWonderland.html   the whole game: page, code and sprites in one file
  README.md               this file
  pocket-wonderland.png   the banner above
  img/                    the icons in this README
```

It lives under `software/`, so the Pages workflow does not publish it and
the badge gate is untouched. The published site still plays from the badge.

## <img src="img/c-alice.png" width="32" height="32" alt=""> Play

Open `PocketWonderland.html`. There is nothing to install and no server.

| Action | Phone | Desktop |
| --- | --- | --- |
| Move | swipe, tap a square, or the pad | arrow keys or WASD |
| Talk to someone | walk into them | walk into them |
| Undo | undo button | Z or Backspace |
| Reset the stage | reset button | R |
| Edit the room | ✎ | ✎ |

Push every rock onto a heart button and the door opens. Walk through it to
win. Each stage has a par: the fewest moves it can be solved in, found by a
solver, not guessed.

## <img src="img/t-door.png" width="32" height="32" alt=""> The stages

| | # | Stage | Par | What it teaches |
| :---: | ---: | --- | ---: | --- |
| | | **I. The Garden and the Cards** | | |
| <img src="img/c-rabbit.png" width="36" height="36" alt=""> | 1 | Down the Rabbit Hole | 10 | pushing a rock onto a button |
| <img src="img/c-hatter.png" width="36" height="36" alt=""> | 2 | The Hatter's Gate | 21 | a lever raises a gate; a rock in the gate jams it |
| <img src="img/c-cheshire.png" width="36" height="36" alt=""> | 3 | The Grinning Gap | 37 | talk to the Cheshire Cat twice and he fades away |
| <img src="img/c-queen.png" width="36" height="36" alt=""> | 4 | Painting the Roses Red | 30 | the Queen guards the door until you bring her cards |
| <img src="img/t-teacup.png" width="36" height="36" alt=""> | 5 | A Very Merry Unbirthday | 55 | all of the above at once |
| | | **II. The Stolen Tarts** | | |
| <img src="img/c-dormouse.png" width="36" height="36" alt=""> | 6 | The Sleepy Dormouse | 46 | one rock, two buttons: the Dormouse presses one |
| <img src="img/c-soldier.png" width="36" height="36" alt=""> | 7 | The Card Guard | 84 | march the soldiers out of the doorways |
| <img src="img/c-tweedledum.png" width="36" height="36" alt=""> | 8 | Tweedle Trouble | 75 | bump one twin and the other steps the opposite way |
| <img src="img/c-caterpillar.png" width="36" height="36" alt=""> | 9 | Advice from a Caterpillar | 93 | two rocks, tight lanes, no room for mistakes |
| <img src="img/t-card.png" width="36" height="36" alt=""> | 10 | The Trial of the Knave | 72 | the twins, a soldier and the Dormouse together |
| | | **III. Through the Rabbit Holes** | | |
| <img src="img/t-hole.png" width="36" height="36" alt=""> | 11 | Down the Other Holes | 51 | rabbit holes link in pairs; rocks fall through too |
| <img src="img/t-tears.png" width="36" height="36" alt=""> | 12 | The Pool of Tears | 43 | sink rocks into a bridge, or shrink and swim |
| <img src="img/t-drink.png" width="36" height="36" alt=""> | 13 | Drink Me, Eat Me | 43 | little doors for a small Alice, who is too weak to push |
| <img src="img/c-dodo.png" width="36" height="36" alt=""> | 14 | The Caucus-Race | 35 | one-way tracks, and a soldier who paints white roses red |
| <img src="img/t-castle.png" width="36" height="36" alt=""> | 15 | The Queen's Castle | 71 | everything from chapter III |

Each stage unlocks the next. A character closes every stage with a line
that leads into the next one.

## <img src="img/c-rabbit.png" width="32" height="32" alt=""> Who is in Wonderland

| | Character | Bump into them and they |
| :---: | --- | --- |
| <img src="img/c-alice.png" width="40" height="40" alt=""> | Alice | are you |
| <img src="img/c-rabbit.png" width="40" height="40" alt=""> | White Rabbit | talk: a new line, often a hint, each time |
| <img src="img/c-hatter.png" width="40" height="40" alt=""> | Mad Hatter | talk: riddles, tea, and the occasional real hint |
| <img src="img/c-caterpillar.png" width="40" height="40" alt=""> | Caterpillar | talk: "Who are YOU?", then good advice |
| <img src="img/c-dodo.png" width="40" height="40" alt=""> | Dodo | talk: he runs the Caucus-race |
| <img src="img/c-cheshire.png" width="40" height="40" alt=""> | Cheshire Cat | talk, then fade away and clear the way |
| <img src="img/c-queen.png" width="40" height="40" alt=""> | Queen of Hearts | refuse until every card is collected, then step aside |
| <img src="img/c-soldier.png" width="40" height="40" alt=""> | Card Soldier | march one square the way you bumped him; flat, so no buttons; paints white roses red |
| <img src="img/c-dormouse.png" width="40" height="40" alt=""> | Dormouse | shuffle one square; heavy enough to press a button |
| <img src="img/c-tweedledum.png" width="40" height="40" alt=""> <img src="img/c-tweedledee.png" width="40" height="40" alt=""> | Tweedledum and Tweedledee | contrariwise: the other twin steps the opposite way |

Moving a character counts as a move. Talking alone is free.

## <img src="img/t-rock.png" width="32" height="32" alt=""> The pieces

| | Piece | Rule |
| :---: | --- | --- |
| <img src="img/t-wall.png" width="40" height="40" alt=""> | Wall | nothing passes |
| <img src="img/t-floor.png" width="40" height="40" alt=""> | Floor | walk on it |
| <img src="img/t-rock.png" width="40" height="40" alt=""> | Rock | walk into it to push it one square |
| <img src="img/t-button.png" width="40" height="40" alt=""> | Heart button | pressed by a rock or the Dormouse; when all are pressed, the door opens |
| <img src="img/t-door.png" width="40" height="40" alt=""> | Door | walk through it, once open, to win |
| <img src="img/t-lever.png" width="40" height="40" alt=""> | Lever | step on it to raise or lower every gate |
| <img src="img/t-gate.png" width="40" height="40" alt=""> | Gate | a wall while down; jams the lever if a rock sits in it |
| <img src="img/t-card.png" width="40" height="40" alt=""> | Card | pick them all up for the Queen |
| <img src="img/t-hole.png" width="40" height="40" alt=""> | Rabbit hole | holes link in pairs, ringed in matching colours; Alice and rocks come out of the twin |
| <img src="img/t-tears.png" width="40" height="40" alt=""> | Pool of tears | too deep to wade; small Alice swims |
| <img src="img/t-bridge.png" width="40" height="40" alt=""> | Sunk rock | a rock pushed into the pool sinks and becomes a stepping stone |
| <img src="img/t-drink.png" width="40" height="40" alt=""> | Drink Me | Alice shrinks: through little doors and across the pool, but too weak to push |
| <img src="img/t-eat.png" width="40" height="40" alt=""> | Eat Me | Alice grows back to her proper size |
| <img src="img/t-little.png" width="40" height="40" alt=""> | Little door | only small Alice fits; rocks never do |
| <img src="img/t-roses.png" width="40" height="40" alt=""> | White roses | thorns: nothing passes until a Card Soldier paints them |
| <img src="img/t-painted.png" width="40" height="40" alt=""> | Painted roses | red now, and safe to walk through |
| <img src="img/t-track.png" width="40" height="40" alt=""> | Race track | carries Alice to its end, one way only |

## <img src="img/t-key.png" width="32" height="32" alt=""> Build a room

Press ✎ on any stage to remix a copy of it, or **+ New room** in the menu.

- Paint with the palette: every piece and every character above.
- **Undo** and **redo** cover every stroke, resize, theme change and edit.
- **Erase** removes anything.
- **💬 lines** writes what a character says.
- **Check** proves the room can be solved and sets its par.
- **Play** test-runs it; ✎ goes back to editing.
- Four themes: garden, tea party, palace and castle.

**Copy room** gives you the room as text, plus a version in the format of the
official level studio (`stages/community/`). In that version, characters,
cards and the new pieces become floor or wall, since the studio does not
know them. A room meant for the official game still goes through
`npm run maker` and **Check** there.

Rooms and progress are saved in the browser you play in. They do not move
between browsers, devices or web addresses.

## <img src="img/t-button.png" width="32" height="32" alt=""> How it was made and checked

- Every stage was searched exhaustively for its shortest solution. That
  solution is its par, and the replay of it is a test.
- The characters and pieces are part of the puzzle, not decoration. In
  stages 3, 4, 6, 7, 8 and 10 the stage cannot be solved without dealing
  with its character. In stages 11 to 15 the shortest solution uses the
  stage's new pieces. The Caterpillar and the storytellers of chapter III
  give hints and story without changing the par.
- All fifteen stages were played to par through the real page, by keyboard
  on a desktop and by touch on a phone-sized screen.

## <img src="img/t-card.png" width="32" height="32" alt=""> Credits and licence

MIT, like the rest of `software/`.

- The board art, Alice, the White Rabbit, the Cheshire Cat, the Mad Hatter
  and the Queen of Hearts come from this repository's `assets/`.
- The Caterpillar, Card Soldier, Dormouse, Tweedledum, Tweedledee, Dodo and
  the tiles for rabbit holes, the pool of tears, white roses, little doors,
  race tracks, Drink Me, Eat Me and castle walls are new drawings.
- The banner is a new illustration from the same sprites.
- The story follows Lewis Carroll's *Alice's Adventures in Wonderland* (1865).
