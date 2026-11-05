Rock, paper, rival is built by two accounts working as a pair: **yassinelakchouch** and **yassine33fun-cyber**.

## The cycle

1. **An issue first.** Every change starts as an issue, labelled by what it touches and assigned to the one who'll do it.
2. **A board before code.** Anything visible gets a design board first (label `board`): its components and their states. Code starts once the board is approved.
3. **On `dev`, one change per PR.** The work lands on `dev`, and each change goes to `main` in its own `dev` → `main` PR whose description says `Closes #n`.
4. **Merged by the other.** Commits carry `Co-authored-by:` for the partner (label `pair`). Whoever didn't open the PR merges it, with a merge commit, never a squash.
5. **Green before merge.** CI must pass (build, unit tests, end-to-end flows, audit). Pages deploys `main`.

## Labels

| Label | For |
|---|---|
| `board` | needs or has a design board first |
| `loader` | the loading chant (board R-04) |
| `arena` | the match: rings, faces, keys, rounds |
| `sound` | synthesized sounds and the Sound switch |
| `motion` | animation and reduced motion |
| `a11y` | keyboard, screen readers, contrast |
| `test` | unit and end-to-end flows |
| `documentation` | the README, the plan and this wiki |
| `pair` | done together: commits carry a co-author line |
