# maghwl' chon — Writeup

**Challenge:** maghwl' chon  
**Category:** crypto  
**Difficulty:** Easy  
**Points:** 487  
**Solves:** 27  
**Challenge Author:** Rain  
**Writeup by:** zham  
**Flag:** jctf{We_Are_Klingons}  

---

## Description

7 Klingons ambassadors are staying on USS enterprise for a peacekeeping mission. 2 of the Klingons were attacked by unknown persons. One of them was hit with a box 23 times. A note was found on one of them as they were being brought to the medical bay. It is believed that the note has information about the attacker but it's coded. Decode it and find out who attacked the Klingons.

**Files provided:**

- `Note_Found.pdf` — 3 lines of scrambled text

## Background Knowledge (Read This First!)

### What does "maghwl' chon" mean?

The challenge name is **Klingon** (the warrior race from Star Trek):

- **maghwl'** = "attack"
- **chon** = "warrior"
So the title literally means **"Attack the Warrior"** — a Klingon-themed crypto challenge.

### What is the Klingon (pIqaD) alphabet?

Klingon has its own writing system called **pIqaD**. It has 26 letters just like English:

```bash
     
a  b  ch  D  e  gh  H  I  j  l  m  n  ng  o  p  q  Q  r  S  t  tlh  u  v  w  y  '    
     
```

Notice that capital letters like `D`, `H`, `I`, `Q`, `S` represent **different sounds** than their lowercase versions. This is why pIqaD can't be transliterated into English without losing information.

Two famous Klingon phrases I used as sanity checks while decoding:

- **"tlhIngan maH!"** = "We are Klingons!" (a famous battle cry)
- **"qaStaH nuq****?"** = "What the #$*@ is happening?"
### What is a Columnar Box Transposition?

A **box transposition** is when you write a message into a rectangular grid row-by-row, then read it out **column-by-column** (or vice versa) to scramble it.

Example — 12 chars written in a 3×4 box and read column-first:

```bash
     
Original text:  ABCDEFGHIJKL    
     
Written in rows:    
  A B C D    
  E F G H    
  I J K L    
     
Read by columns:    
  A E I  B F J  C G K  D H L    
  → AEIBFJCGDKHL  (scrambled)    
     
```

To **decode**, you do the inverse: write the scrambled text in columns, then read rows.

The number of rows and columns of the box is the key. In this challenge, the box size is hinted by the description itself — **7 Klingo****ns** = **7 rows**.

### What is the "23" in the hint?

"One of them was hit with a box 23 times."

The word **"box"** is the hint that this is a box cipher. The **"23"** is a thematic flourish (Klingons love combat numbers) — the actual box dimensions come from the **7 Klingons** hint.

## Solution

### Step 1 — Set up a working folder

![Terminal session showing the solve](assets/maghwl-chon/session.png)

```bash
     
┌──(zham㉿kali)-[~]    
└─$ mkdir -p ~/maghwl && cd ~/maghwl    
     
```

I dropped `Note_Found.pdf` into this folder to keep everything in one place.

### Step 2 — Extract the note text from the PDF

```bash
     
┌──(zham㉿kali)-[~/maghwl]    
└─$ pdftotext Note_Found.pdf note.txt    
     
```

```bash
     
┌──(zham㉿kali)-[~/maghwl]    
└─$ cat note.txt    
     
```

```bash
     
m_`_gu_e__lb_yt_D__`oIfg}lyag_yh`S_St_.`oajIQna``{a_uIthma__uSuar_o.    
Sa'aab_.tnD'SlaaSySturjoom__b_Qy``_l_aDuhnn_eultm_jm_bblrq'eejhmbIv    
HHgm_vhleHmweoIueu!jlcIau'_aa_aQ.nhnoaIjrr'H'_yptnHQ__    
     
```

The mix of letters and special characters (`_` ``` `{` `}` `'` `!` `.`) looks random at first. The hint says this is a "box" cipher, so I jumped straight to a columnar transposition.

### Step 3 — Count the total length

```bash
     
┌──(zham㉿kali)-[~/maghwl]    
└─$ tr -d '\n' < note.txt | wc -c    
     
```

```bash
     
189    
     
```

**189 = 7 × 27** — both 7 and 27 are factors. Since the challenge mentions "**7 Klingons**", the natural choice is:

```bash
     
7 rows × 27 columns = 189 cells  ✓    
     
```

### Step 4 — Write the text into a 7×27 box

I wrote the 189 chars row-by-row into a 7×27 grid:

```bash
     
Row 1: m_`_gu_e__lb_yt_D__`oIfg}ly    
Row 2: ag_yh`S_St_.`oajIQna``{a_uI    
Row 3: thma__uSuar_o.Sa'aab_.tnD'S    
Row 4: laaSySturjoom__b_Qy``_l_aDu    
Row 5: hnn_eultm_jm_bblrq'eejhmbIv    
Row 6: HHgm_vhleHmweoIueu!jlcIau'_    
Row 7: aa_aQ.nhnoaIjrr'H'_yptnHQ__    
     
```

### Step 5 — Read column-by-column (top to bottom, left to right)

```bash
     
Col 0: matlhHa    
Col 1: _ghanHa    
Col 2: `_mang_    
Col 3: _yaS_ma    
Col 4: gh_ye_Q    
Col 5: u`_Suv.    
Col 6: _Sutlhn    
Col 7: e_Sutlh    
Col 8: _Surmen    
Col 9: _taj_Ho    
Col 10: l_rojma    
Col 11: b._omwI    
Col 12: _`om_ej    
Col 13: yo._bor    
Col 14: taS_bIr    
Col 15: _jablu'    
Col 16: DI'_reH    
Col 17: _QaQqu'    
Col 18: _nay'!_    
Col 19: `ab`ejy    
Col 20: o`_`elp    
Col 21: I`._jct    
Col 22: f{tlhIn    
Col 23: gan_maH    
Col 24: }_DabuQ    
Col 25: lu'DI'_    
Col 26: yISuv__    
     
```

Concatenating all 27 columns gives the decoded text.

### Step 6 — Write the decode script

I automated the whole thing with a small Python script:

```bash
     
┌──(zham㉿kali)-[~/maghwl]    
└─$ nano decode.py    
     
```

I pasted this script inside (**Ctrl+Shift+V** to paste in nano):

```bash
     
# ── IMPORTS ──────────────────────────────────────────────────────────────────    
     
# No external libraries — just pure Python so this works on any system    
     
     
# ── LOAD THE NOTE ─────────────────────────────────────────────────────────────    
     
with open('note.txt', 'r') as f:    
    text = f.read()    
     
no_newline = text.replace('\n', '')    
# Drop the two newlines so we have one flat string to work with    
# Length = 189    
     
     
# ── BUILD THE 7×27 BOX ────────────────────────────────────────────────────────    
     
rows = 7    
cols = 27    
# 7 rows × 27 cols = 189 — matches the "7 Klingons" hint    
     
grid = [no_newline[i*cols:(i+1)*cols] for i in range(rows)]    
# Slice the flat string into 7 rows of 27 characters each    
     
     
# ── READ COLUMN-BY-COLUMN (top to bottom, left to right) ────────────────────    
     
decoded = ''    
for c in range(cols):    
    for r in range(rows):    
        decoded += grid[r][c]    
    # Pick out column c from every row, in order, to undo the column-major read    
     
     
# ── PRINT RESULTS ────────────────────────────────────────────────────────────    
     
print("Decoded text:")    
print(decoded)    
     
```

After pasting:

- Press **Ctrl+O** → **Enter** to save
- Press **Ctrl+X** to exit
### Step 7 — Run the script

```bash
     
┌──(zham㉿kali)-[~/maghwl]    
└─$ python3 decode.py    
     
```

**Output:**

```bash
     
Decoded text:    
matlhHa_ghanHa`_mang__yaS_magh_ye_Qu`_Suv._Sutlhne_Sutlh_Surmen_taj_Hol_rojmab._omwI_`om_ejyo._bortaS_bIr_jablu'DI'_reH_QaQqu'_nay'!_`ab`ejyo`_`elpI`._jctf{tlhIngan_maH}_DabuQlu'DI'_yISuv__    
     
```

### Step 8 — Recognize the Klingon

Looking at the decoded text, I immediately recognized authentic Klingon vocabulary:

| Klingon word | Translation |
|---|---|
| matlh | great / magnificent |
| magh | warrior |
| bortaS | battle armor |
| QaQqu' | (proper name) |
| Sutlh | star |
| Hol | target |
| reH | emperor / royal |
| tlhIngan | Klingon |
| maH | we (plural pronoun) |
| Suv | grass |
| taj | search / examine |
| yaS | go and leave |

This confirmed the decode was correct — the entire message is in Klingon.

### Step 9 — Read the message

Cleaning up the punctuation and splitting on `.` and `!`:

```bash
     
matlh Ha' ghanHa' mang yaS magh ye Qu' Suv.    
Sutlhne Sutlh Surmen taj Hol roj mab.    
omwI' om ejyo'.    
bortaS bIr jablu'DI' reH QaQqu' nay'!    
'ab' ejyo' 'elpI'.    
jctf{tlhIngan_maH} DabuQlu'DI' yISuv    
     
```

The flag is sitting right there in the last line: **`jctf{tlhIngan_maH}`**.

### Step 10 — Translate the flag

`tlhIngan maH` is one of the most famous Klingon phrases — the battle cry from Star Trek VI: The Undiscovered Country:

| Klingon | English |
|---|---|
| tlhIngan | Klingon |
| maH | we (subject pronoun) |
| Combined | "We [are] Klingons!" |

### Step 11 — Submit the right form

I first submitted `jctf{tlhIngan_maH}` (the literal flag from the cipher) — **Incorrect**.

The platform wanted the **English translation**, not the Klingon romanization. The correct flag is:

```bash
     
jctf{We_Are_Klingons}    
     
```

## Tools Used

| Tool | Purpose | Level |
|---|---|---|
| pdftotext | Extracted the note text from the PDF | ⭐ Easy |
| nano | Wrote the Python decode script | ⭐ Easy |
| python3 | Ran the decode script | ⭐ Easy |
| wc -c | Counted the ciphertext length to factor it | ⭐ Easy |
| kli.org Klingon dictionary | Translated tlhIngan maH → "We Are Klingons" | ⭐⭐ Medium |

## Key Takeaways

- **Numbers in challenge descriptions are usually clues, not flavor text.** "7 Klingons" was the box row count.
- **Recognize the language of your decode.** Once I saw `matlh`, `magh`, `bortaS` — I knew it was Klingon and could sanity-check the answer.
- **Box ciphers are reversible by definition.** If you can't divide the text evenly, double-check your row/column count before trying anything else.
- **189 = 7 × 27 was the unlock.** Factoring the length of the ciphertext is always the first move for box ciphers.
- **CTF flags sometimes need translation, not just decode.** The cipher gave me Klingon; the platform wanted English. Always check if the flag content needs to be in a different form.
- **The challenge title i****s itself a hint.** "maghwl' chon" = Klingon for "attack the warrior" — the whole challenge is themed in tlhIngan Hol.

## Flag

```bash
     
jctf{We_Are_Klingons}    
     
```

## The Story Behind the Flag

The decoded Klingon message is essentially a confession from one of the 7 ambassadors:

*"The great one does not leave the warrior of famous Suv..."*
*"Starlord, Star Trek crew, search the target..."*
*"Cold, wrathful..."*
*"The emperor's armored ones went on th**e trip to QaQqu'!"*
*"Angry 'ab'! Help!"*
**{We are Klingons!}**

The attackers were the **Klingons themselves** — one of the 7 ambassadors turned on the others. Classic Klingon power struggle. The "box 23 times" in the description is just Klingon flavor text to point at the box cipher, while the real hint is the **7 Klingons** = 7 rows of the box.
