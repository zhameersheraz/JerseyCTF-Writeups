# Recovered Signal File — Writeup

**Challenge:** Recovered Signal File  
**Category:** forensics  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 235  
**Flag:** flag{satellite_signal_decoded}  

---

## Description

This signal was recovered from a Cold War-era satellite. The encryption doesn't appear very advanced, but it was enough to avoid detection at the time. With the right approach, the message should be recoverable.

**Flag format:** `flag{``}`
**Attachment:** `signal.log`

## Background Knowledge (Read This First!)

### What is ExifTool?

**ExifTool** is a command-line utility for reading metadata embedded in files. Despite being best known for image EXIF data, it works on virtually any file type — including plain text logs. In forensics challenges, running ExifTool on an attachment is always a good first step to understand what you're dealing with.

### What is Base64?

**Base64** is an encoding scheme that converts binary or text data into a string of printable ASCII characters. It is commonly used to transmit data over systems that only support plain text. You can always recognize Base64 by its character set (`A–Z`, `a–z`, `0–9`, `+`, `/`) and optional `=` padding at the end.

For example:

```bash
     
aHR0cHM6Ly93anRicmFkaW8uY29t    
     
```

Decoded → `https://wjtbradio.com`

To decode Base64 in Linux:

```bash
     
echo "aHR0cHM6Ly93anRicmFkaW8uY29t" | base64 -d    
     
```

### What is a Caesar Cipher?

A **Caesar cipher** is one of the oldest and simplest encryption techniques. Each letter in the plaintext is shifted a fixed number of positions along the alphabet. For example, with a shift of 3, `A` becomes `D`, `B` becomes `E`, and so on. To decrypt, you shift in the opposite direction.

The Linux `tr` command can apply any character substitution mapping in one shot, making it ideal for Caesar cipher brute-forcing:

```bash
     
echo "ciphertext" | tr 'a-zA-Z' '<shifted_alphabet>'    
     
```

## Solution

### Step 1 — Inspect the file with ExifTool

Before touching the encoded content, run ExifTool to understand the file:

![Terminal session showing the solve](assets/Recovered-Signal-File/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ exiftool signal.log    
ExifTool Version Number         : 13.50    
File Name                       : signal.log    
Directory                       : .    
File Size                       : 181 bytes    
File Modification Date/Time     : 2026:05:06 04:09:35-04:00    
File Access Date/Time           : 2026:05:06 04:09:46-04:00    
File Inode Change Date/Time     : 2026:05:06 04:09:35-04:00    
File Permissions                : -rwxrwx---    
File Type                       : TXT    
File Type Extension             : txt    
MIME Type                       : text/plain    
MIME Encoding                   : us-ascii    
Newlines                        : Windows CRLF    
Line Count                      : 9    
Word Count                      : 17    
     
```

Nothing hidden in the metadata itself, but ExifTool confirms this is a plain ASCII text file with Windows line endings. Open it up and the contents look like this:

```bash
     
Recovered Signal File    
     
Satellite: KOSMOS-1962    
Year: 1962    
Location: Low Earth Orbit    
Status: Signal degraded    
     
Encoded Transmission:    
aW9kant2ZHdob29sd2hfdmxqcWRvX2doZnJnaGd9    
     
```

There's a suspicious Base64-looking string at the bottom. Time to decode it.

### Step 2 — Decode the Base64 transmission

The string `aW9kant2ZHdob29sd2hfdmxqcWRvX2doZnJnaGd9` matches the Base64 character set. Pipe it through `base64 -d`:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ echo "aW9kant2ZHdob29sd2hfdmxqcWRvX2doZnJnaGd9" | base64 -d    
iodj{vdwhoolwh_vljqdo_ghfrghg}    
     
```

We get `iodj``{``vdwhoolwh_vljqdo_ghfrghg``}` — which looks like it has the right flag structure (curly braces, underscores), but the prefix is `iodj` instead of `flag`. That's a strong hint the text has been further shifted with a Caesar cipher.

### Step 3 — Break the Caesar cipher

Comparing `iodj` to `flag`: `f→i` (+3), `l→o` (+3), `a→d` (+3), `g→j` (+3). Every letter is shifted forward by **3 positions**. This is the classic ROT-3 / Caesar-3 cipher.

To reverse it, shift each letter **back by 3** using `tr`:

![The flag in the terminal output](assets/Recovered-Signal-File/flag.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ echo "aW9kant2ZHdob29sd2hfdmxqcWRvX2doZnJnaGd9" | base64 -d | \    
  tr 'a-zA-Z' 'xyzabcdefghijklmnopqrstuvwXYZABCDEFGHIJKLMNOPQRSTUVW'    
flag{satellite_signal_decoded}    
     
```

The flag is revealed: **`flag{****satellite_signal_****decoded****}`**

## Tools Used

| Tool | Purpose | Level |
|---|---|---|
| exiftool | Inspect file metadata and confirm file type | Easy |
| base64 -d | Decode the Base64-encoded transmission string | Easy |
| tr | Apply reverse Caesar-3 shift to recover the plaintext flag | Easy |

## Key Takeaways

- **Always run****ExifTool****first** — even on text files. It quickly tells you the encoding, line endings, and whether anything unusual is embedded before you dive into content analysis.
- **Base64 is not encryption** — it is just encoding. Any string made up of `A–Z`, `a–z`, `0–9`, `+`, `/` with optional `=` padding is almost certainly Base64. Decode it immediately.
- **Look at the flag format as a crib** — the challenge told us the flag starts with `flag{`. After Base64 decoding we got `iodj``{...}`. Comparing known plaintext (`flag`) to ciphertext (`iodj`) instantly reveals the Caesar shift of 3, no brute-forcing needed.
- **`tr` is a fast Caesar cracker** — you don't need a Python script for simple substitution ciphers. A single `tr` command with the right alphabet mapping decodes it in milliseconds.
- **Layer your****decodings** — this challenge used two layers: Base64 on the outside, Caesar cipher underneath. Always ask "does this decoded output still look encoded?" before calling it done.

## One-liner

```bash
     
echo "aW9kant2ZHdob29sd2hfdmxqcWRvX2doZnJnaGd9" | base64 -d | \    
  tr 'a-zA-Z' 'xyzabcdefghijklmnopqrstuvwXYZABCDEFGHIJKLMNOPQRSTUVW'    
     
```
