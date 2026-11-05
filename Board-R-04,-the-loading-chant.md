The loader is already the game: two fists count "Rock… Paper… Scissors…" with the game's own ticks, then fly into the rings as the arena opens. Built in #22, matched to the board frame by frame in #26.

## The stage

Each board frame is a whole screen of **720 × 420**. The loader keeps those proportions on any screen: every size is the board's number times a unit taken from the screen, which is 2 on a 1440 × 900 desktop.

## The six frames

| Frame | What happens |
|---|---|
| 01 Open | both fists pump together, slowly; "Rock, paper, rival" fades in; the cream pill says "Tap or press any key" |
| 02 Tap | the first tap or key opens audio and starts the count: "Rock…", the rival's fist rises, "tick" |
| 03 Beat 2 | "Paper…", the other fist rises; the tick climbs a step |
| 04 Beat 3 | "Scissors…", quicker; the stage tightens around the fists |
| 05 Shoot | the fists arc into two rings around an orange "shoot!"; the faces open their eyes; the arena is ready |
| 06 Motion off | the title, two rings at ease and Play; one press and the arena is there |

## Sound

| Moment | Sound |
|---|---|
| Beats 1 · 2 · 3 | a low tick at 330 · 392 · 494 Hz, 80 ms |
| Shoot | the reveal |

## Rules

- **Sound needs a tap:** browsers keep audio locked until the page is touched, so the tap starts the count.
- **Length:** about 2.2 s from the tap to the arena; any key during the count skips to the arena without playing a move.
- **Every load:** it plays on every load.
- **Sound off** is honoured: the count runs silently.
- **After the count:** the arena's keys rise in, 60 ms apart, and screen readers hear "Best of five against the rival. Pick rock, paper or scissors."
