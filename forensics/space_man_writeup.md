# Space Man — Writeup

**Challenge:** Space Man  
**Category:** forensics  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 160  
**Challenge Author:** Evan Su  
**Writeup by:** zham  
**Flag:** jctf{we_choose_to_go_to_the_moon}  

---

## Description

The world witnessed the space race in the 1960s, a battle between two superpowers to see who could reach the Moon first. Throughout the decade, both sides spied on each other, hoping to gain intel on the other's progress. Our agents have uncovered this image behind enemy lines. There might be some good intel within. We think the key is one of the most important space projects that paved the way for us to get to the Moon. One of their missions was pretty scary, though. Thank goodness the crew knew how to handle the dizzying situation. That's all the information I have. Good luck...

**Attachment:** `Space_Man.png`

## Background Knowledge (Read This First!)

### What is steganography?

**Steganography** is the practice of hiding secret data inside an ordinary, innocent-looking file. Unlike encryption — which scrambles data so it cannot be read — steganography hides the fact that a secret message exists at all. A PNG image with a flag hidden in it looks completely normal to anyone who opens it in a photo viewer.

Common steganography techniques in CTF challenges include:

- **LSB (Least Significant Bit)** — hiding data in the lowest bits of each pixel's color values
- **Appended data** — attaching a file to the end of an image after the image data ends
- **Metadata** — hiding text in EXIF or other metadata fields
### What is LSB steganography?

Every pixel in a color image is made up of color channels (Red, Green, Blue). Each channel is stored as a number from 0–255. The **least significant bit** is the rightmost bit of that number — changing it shifts the color value by just 1, which is completely invisible to the human eye.

By replacing the LSBs of pixels with the bits of a secret message, you can hide data inside an image with no visible change to the picture. The tool **zsteg** automates scanning PNG images for this kind of hidden data.

### What is the Vigenère cipher?

The **Vigenère cipher** is a classical encryption method that uses a keyword to shift letters. Each letter of the plaintext is shifted by the corresponding letter of the repeating key, similar to multiple Caesar ciphers layered together.

To **encrypt**: `ciphertext = (plaintext + key) mod 26`
To **decrypt**: `plaintext = (ciphertext - key) mod 26`

Example with key `"gem"`:

```bash
     
Plaintext:   h  e  l  l  o    
Key:         g  e  m  g  e    
Ciphertext:  n  i  x  s  s    
     
```

If you know (or can guess) the key, decryption is straightforward. In CTFs the key is often hinted at in the challenge description.

### What was the Gemini program?

**Project Gemini** was NASA's second human spaceflight program, running from 1961 to 1966. Its missions developed the techniques — spacewalking, orbital rendezvous, docking — that made the Apollo Moon landings possible. It was one of the most important programs "that paved the way for us to get to the Moon."

**Gemini 8** (March 1966) experienced a terrifying in-flight emergency: a thruster malfunctioned and sent the spacecraft into an uncontrolled spin — reaching one revolution per second. Astronaut Neil Armstrong managed to regain control and perform an emergency landing. The crew "knew how to handle the dizzying situation."

## Solution

### Step 1 — Check image metadata

Start with basic file inspection:

![Terminal session showing the solve](assets/Space-Man/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ exiftool Space_Man.png    
File Type                       : PNG    
Image Width                     : 1812    
Image Height                    : 1272    
Color Type                      : RGB with Alpha    
     
```

The image is a standard PNG with an alpha channel (RGBA). No flag in the metadata — the secret must be hidden in the pixel data itself.

### Step 2 — Scan for hidden LSB data with zsteg

**zsteg** automatically scans all bit planes and channel combinations of a PNG looking for recognizable data:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ zsteg Space_Man.png 2>/dev/null | head -30    
     
b1,g,lsb,xy         .. file: OpenPGP Public Key    
b1,g,msb,xy         .. file: OpenPGP Public Key    
b1,rgb,lsb,xy       .. text: "pgfn{jm_ilawfm_zs_sw_gw_zlq_ubwt}"    
b1,abgr,msb,xy      .. file: OpenPGP Secret Key    
...    
     
```

The third result stands out immediately:

```bash
     
b1,rgb,lsb,xy  →  pgfn{jm_ilawfm_zs_sw_gw_zlq_ubwt}    
     
```

This is hidden in the **1 least-significant bit** of the **RGB channels**, scanned left-to-right. The curly braces `{}` match the CTF flag format, but the prefix is `pgfn` instead of `jctf` — meaning the flag text has been encrypted before being hidden.

### Step 3 — Identify the cipher

Comparing the known flag prefix to the extracted text:

```bash
     
Known:     j  c  t  f    
Extracted: p  g  f  n    
Shifts:    +6 +4 -14 +8  (mod 26)    
           = 6  4  12  8    
Key chars: g  e  m  i  ...    
     
```

Each letter is shifted by a different amount — that rules out a simple Caesar cipher (fixed shift) and points to **Vigenère**. The shift values spell out `g, e, m, i` — the start of **"gemini"**, confirming the key.

### Step 4 — Decrypt the flag

Write a short Python Vigenère decryption function and apply the key `"gemini"`:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 << 'EOF'    
def vigenere_decrypt(ctext, key):    
    key = key.lower()    
    result = []    
    ki = 0    
    for c in ctext:    
        if c.isalpha():    
            shift = ord(key[ki % len(key)]) - ord('a')    
            base = ord('a') if c.islower() else ord('A')    
            result.append(chr((ord(c) - base - shift) % 26 + base))    
            ki += 1    
        else:    
            result.append(c)    
    return ''.join(result)    
     
ciphertext = "pgfn{jm_ilawfm_zs_sw_gw_zlq_ubwt}"    
print(vigenere_decrypt(ciphertext, "gemini"))    
EOF    
     
jctf{we_choose_to_go_to_the_moon}    
     
```

The flag is JFK's famous 1962 speech: *"We choose to go to the Moon."*

## Tools Used

| Tool | Purpose | Level |
|---|---|---|
| exiftool | Check image metadata for obvious clues | Easy |
| zsteg | Scan PNG bit planes for hidden LSB data | Medium |
| python3 | Vigenère decrypt the extracted ciphertext | Easy |

## Key Takeaways

- **Read the description carefully** — every sentence in this challenge was a clue. The word "dizzying" alone pointed directly to Gemini 8 and the key.
- **zsteg is your first tool for PNG steganog****raphy** — it scans all bit planes automatically and labels results by readability. Any line showing readable text is worth investigating.
- **Flag format is a known-plaintext gift** — if you know a ciphertext starts with the encrypted form of `jctf`, you can recover the first four key characters instantly. In this case `g, e, m, i` spelled out the beginning of `gemini`.
- **Two-layer challenges are common** — hiding AND encrypting means you need to solve both steps. Finding the ciphertext with zsteg was only half the work; identifying and breaking the Vigenère cipher was the other half.

## Clue Breakdown

The challenge description is packed with hints:

| Clue | Meaning |
|---|---|
| "There might be some good intel within" | The flag is hidden inside the image |
| "The key is one of the most important space projects that paved the way for us to get to the Moon" | The cipher key is a NASA program name |
| "One of their missions was pretty scary, though" | One specific mission of that program had an emergency |
| "Thank goodness the crew knew how to handle the dizzying situation" | Gemini 8 — uncontrolled spinning (dizzying!) |

Putting it together: the **key is "gemini"**, the program responsible for Gemini 8.

## What Was Actually Happening?

The challenge had two layers of protection:

| Layer | Technique | Tool to Solve |
|---|---|---|
| Hiding | LSB steganography in RGB channels of a PNG | zsteg |
| Encrypting | Vigenère cipher with key "gemini" | Python / known-plaintext |

The image itself — a photograph of the Soviet **Vostok spacecraft** (which carried Yuri Gagarin, the first human in space) — is thematic flavor. The real data was tucked invisibly into the pixel bits, then encrypted so that even if someone found it, they still needed the key.
