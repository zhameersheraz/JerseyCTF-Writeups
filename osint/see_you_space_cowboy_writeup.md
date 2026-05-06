# See You Space Cowboy — JerseyCTF Writeup

**Challenge:** See You Space Cowboy  
**Category:** OSINT  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 260  
**Challenge Author:** Dean Ebiri  
**Writeup by:** zham  
**Flag:** `jctf{BLUE}`

---

## Description

> In the year 2071, a bounty hunter drifts through the stars, his story ends in a bang followed by a melody to ease him as he draws his final breath. The final transmission has been intercepted - but only the melody remains.
>
> Find the name of this song that helped user the Cowboys closing moments.
>
> Flag format: jctf{TRACKNAME} (Uppercase, No spaces)

---

## Background Knowledge (Read This First!)

### What is Cowboy Bebop?

**Cowboy Bebop** is a critically acclaimed Japanese anime series (1998) set in the year 2071, following a crew of bounty hunters drifting through space aboard a ship called the **Bebop**. The show is famous for its jazz/blues/rock soundtrack composed by **Yoko Kanno** and performed by **The Seatbelts**.

The challenge description directly references the show:
- *"In the year 2071"* → the setting of Cowboy Bebop
- *"a bounty hunter"* → Spike Spiegel, the protagonist
- *"his story ends in a bang"* → Spike's final confrontation with Vicious in the last episode
- *"a melody to ease him as he draws his final breath"* → the song that plays during Spike's death scene
- *"See You Space Cowboy"* → the iconic phrase displayed at the end of every episode, and also the title of an alternate version of the ending theme

### What is the final episode of Cowboy Bebop?

The final episode is **"The Real Folk Blues (Part II)"** — a two-part finale that resolves the story of Spike Spiegel and his past with the Red Dragon Crime Syndicate. The episode ends with Spike storming the Syndicate's headquarters in a one-man assault after the death of Julia, the woman he loved. He defeats Vicious and collapses on the stairs, his fate left ambiguous.

The **music** that plays during this closing scene is the key to solving this challenge.

### What songs play at the end of Cowboy Bebop?

The Cowboy Bebop soundtrack has several iconic tracks:

| Song | Context |
|------|---------|
| `The Real Folk Blues` | Standard ending theme for most episodes |
| `Space Lion` | Replaces the ending theme in "Jupiter Jazz, Pt. II" |
| `Blue` | Replaces the ending theme in the **series finale** — plays during Spike's death |
| `See You Space Cowboy...` | An alternate version of "The Real Folk Blues" used during the final battle |

The challenge asks specifically for the song that plays **as the bounty hunter draws his final breath** — this is the **series finale's closing song**, not the standard ending theme.

---

## Solution — Step by Step

### Step 1 — Identify the Show

The challenge description is packed with direct references to **Cowboy Bebop**:

- *"In the year 2071"* → exact setting of the show
- *"a bounty hunter drifts through the stars"* → Spike Spiegel's life
- *"his story ends in a bang"* → Spike's final shootout
- *"a melody to ease him as he draws his final breath"* → closing music during Spike's death scene
- *"See You Space Cowboy"* → the challenge title itself is the iconic Cowboy Bebop sign-off phrase

This is unambiguously about Cowboy Bebop.

### Step 2 — Identify the Correct Song

The key phrase in the description is:

> *"a melody to ease him as he draws his final breath"*

This refers to the **closing credits song of the final episode** — not the song playing during the battle, but the one that plays as the episode ends and Spike's story concludes.

In the finale **"The Real Folk Blues (Part II)"**, the usual ending theme (`The Real Folk Blues`) is **replaced** by a different song. This is one of only **two times** in the entire series where the standard ending theme is not used. The song that plays instead — accompanying Spike's motionless figure on the staircase and the final fade to stars — is:

> **"Blue"** — performed by The Seatbelts, vocals by Mai Yamane, composed by Yoko Kanno

This song was specifically composed for the series finale and is deeply associated with Spike's death/liberation from his past.

### Step 3 — Format the Flag

The challenge specifies:

> Flag format: `jctf{TRACKNAME}` (Uppercase, No spaces)

The track name is **Blue** → uppercase → **BLUE** → no spaces needed (single word).

```
jctf{BLUE}
```

### Step 4 — Submit

Submit `jctf{BLUE}` to the CTF platform.

✅ **Correct!**

---

## Why Not Other Songs?

| Song | Why it's wrong |
|------|---------------|
| `The Real Folk Blues` | Standard ending theme — does NOT play in the finale |
| `See You Space Cowboy...` | Plays during the **battle**, not Spike's final breath |
| `Space Lion` | Associated with Gren in "Jupiter Jazz" — unrelated to Spike's death |
| `Tank!` | The opening theme — not a death scene song |

The challenge specifically says *"as he draws his final breath"* — this points to the **closing credits song of the finale**, which is definitively **Blue**.

---

## Tools Used

| Tool | Purpose | Level |
|------|---------|-------|
| General knowledge / Google | Identify the anime from challenge description clues | ⭐ Easy |
| Cowboy Bebop Wiki / soundtrack knowledge | Identify which song plays during Spike's death scene | ⭐ Easy |

---

## Key Takeaways

- **Read the challenge description carefully** — every sentence was a direct clue pointing to Cowboy Bebop and specifically to its finale.
- **Pop culture knowledge matters in OSINT** — CTF challenge authors often embed clues in fictional or cultural references that reward domain knowledge.
- **The challenge title is itself a clue** — "See You Space Cowboy" is the iconic Cowboy Bebop sign-off phrase, immediately identifying the source material.
- **Distinguish between songs in the same show** — the challenge tested knowledge of *which specific song* plays at *which specific moment*, not just general knowledge of the show.
