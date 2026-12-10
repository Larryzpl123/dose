# Dose

A push-your-luck browser game about eukaryotic gene regulation.

**Play:** https://larryzpl123.github.io/dose/

Every blood cell carries the same genes, and every gene starts off. Each gene is open in only one cell type. Players draw activator cards to push a gene's expression into their window: too little and the gene stays off, too much and it is toxic.

## How a hand works

1. A gene is flipped. Its **home cell** gets the open window (low and wide, e.g. HBB 12 to 16 for the Erythroblast). Every other cell gets the closed window (3 above the open window's top, only 3 wide, e.g. 19 to 21).
2. Everyone starts at 0. On your turn, **Draw** an activator card (TF +1 to +6) or **Stop**.
3. Each player has 2 **miRNA** cards (-3) for the whole match: use one on yourself or on a rival who is still drawing, or right after a card puts you over your window.
4. Over your window: toxic, out of the hand.
5. The player inside their own window and closest to its top scores 2 points. Ties all score.
6. First to 10 points wins. The starting player rotates every hand.

## Levels of control

| Level | In the game |
|---|---|
| Chromatin | Open window in the home cell vs closed window everywhere else; HDAC (Neutrophil); Wait (T cell, poised chromatin) |
| Transcription | Activator TF cards; Steady +3 (Plasma cell); Sample (Dendritic cell, promoter-proximal pausing); Halt (NK cell, termination) |
| After transcription | miRNA; Draw 2, keep 1 (Megakaryocyte, alternative splicing); Undo (B cell, mRNA decay); Peek (Erythroblast, mRNA surveillance) |
| Between cells | Push (Macrophage) and Release (Mast cell): exosomes carrying activators or miRNAs |

## Cell types

| Cell | Home gene | Ability (uses per match) |
|---|---|---|
| Erythroblast | HBB | Peek (2): see the next card, throw it away if you want |
| Megakaryocyte | PF4 | Draw 2, keep 1 (3) |
| Macrophage | CSF1R | Push (1): give the next card to a rival |
| Neutrophil | MPO | HDAC: 3 HDAC cards (-5) instead of 2 miRNA |
| B cell | CD19 | Undo (1): take back the last card |
| Plasma cell | JCHAIN | Steady +3 (2): add exactly 3 instead of drawing |
| NK cell | PRF1 | Halt (1): a rival takes one last card, then must stop |
| Mast cell | TPSAB1 | Release (2): every rival still drawing goes down 3 |
| Dendritic cell | ITGAX | Sample (6, once per turn): see the next 2 cards, choose which is on top |
| T cell | CD3E | Wait (3): pass without stopping |

The in-game **How to play** page has the full rules, the biology behind every card and ability, and a list of what the game simplifies on purpose.

## Modes

- **Play on this computer:** 2 to 10 seats, each a person or a robot.
- **Play online:** 2 to 10 players on their own devices, joined with a 4-letter room code (Firebase Realtime Database). In the room, players change their name and cell; the host can add robots and remove players before the start. During a game, the other people can vote a player out.
- **Turns:** one at a time (default), or **everyone at once**: all players pick Draw, Stop or a card together each round, and the picks are revealed in turn order. Much faster with many players.
- **Robot speed:** Normal, Fast or Instant.
- **Music:** gentle background music generated live in the browser (no audio files). It is on by default and starts with your first click (browsers block sound before that); turn it off with the note button.
- **Stats:** win rate overall, by cell type, by mode and by number of players, saved in your browser. Copy a summary or download the records as JSON.

## Running it

Everything is one file, `index.html`, with no build step. Open it in a browser, or serve the folder with any static host. Add `?local` to the address and open several tabs to test online play without Firebase.
