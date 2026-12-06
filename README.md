# MELTDOWN — the shrinking word game

**Every long word hides a shorter word inside it. MELTDOWN is the game of finding them all before the word melts away.**

One file, no dependencies, no network: open `index.html` in any browser and play.

## How it works

You are given a word as letter tiles — say, **STARTLING**. Remove exactly one letter. If the letters that remain still spell a real word, the tile melts away and the new word locks in:

STARTLING → STARTING → STARING → STRING → STING → SING → SIN → IN → I

Keep chaining, one letter at a time, until no move exists. Melt a word all the way down to a dead end and you score a **Perfect melt** (+500) and a fresh, longer word. The clock is always running: you have **20 seconds per move**, and every timeout costs one of your **3 shields**. Lose all three and the game is over.

## Rules

- Remove **exactly one letter** per move; the remaining letters, in order, must form a word in the game's dictionary.
- A move scores **(letters in the new word × 10) + (seconds left × 2)** — fast melts pay.
- The screen always shows how many moves are currently possible.
- Stuck? The **Hint** button reveals a next word that keeps the longest melt alive, for −150 points (never below zero).
- Reaching a dead end is a **Perfect melt**: +500 points and the next round begins. Start words get longer as rounds progress.
- Your longest chain of the game is tracked and spelled out on the game-over screen.

## Controls

- **Click / tap** a letter tile to remove that letter.
- **Keyboard:** press a letter key to remove the first matching tile.
- If the result isn't a word, the tile shakes, tells you so, and pops back — your only loss is time.

## The wordplay at its heart

Every long word hides a shorter word inside it; MELTDOWN is the game of finding them all before the word melts away. It turns out English is full of these hidden staircases — *sparkling* melts through *parking* on its way down, *islanders* hides *slander*, *presents* hides *resent* — and each staircase is one letter deep everywhere. The fun is in the double take: a word you have read ten thousand times suddenly shows you the smaller word that was living inside it all along, and then the next one, and the next. It is a game about looking at familiar language until it changes shape.

## About the dictionary

The game ships with an embedded dictionary of 8,790 English words, built for exactly this game. The 16 start words (from *starting* and *breaking* to *startling* and *fractions*) were not guessed: each one was verified by script to hide a complete melt of at least seven removals inside the shipped dictionary, with at least two different first moves. A built-in frequency check keeps the showcased melts made of words people actually know — the deep ends of the staircases are allowed to get Scrabble-strange, as they should.
