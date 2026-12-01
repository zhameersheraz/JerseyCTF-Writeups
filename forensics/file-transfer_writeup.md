# file-transfer — Writeup

**Challenge:** file-transfer  
**Category:** forensics  
**Difficulty:** Hard  
**Points:** 926  
**Solves:** 73  
**Challenge Author:** Noah Jacobson  
**Writeup by:** zham  
**Flag:** jctf{Dah914znHQigIolS-j7xvL5XiYooM4Uce}  

---

## Description

Our network security solution has alerted us to some suspicious traffic from a user's workstation. Can you help us figure out what is going on?

This is the 3rd time this month something happened with this user, we really need to improve our password policies...

**Attachment:** `export.pcap`

## Background Knowledge (Read This First!)

### What is a PCAP?

A **PCAP** (Packet Capture) file is a recording of raw network traffic. Tools like Wireshark and tshark can read it and show you every packet sent and received — what protocol was used, who sent it, what data it contained. In CTFs, PCAP files often hide flags inside the network traffic itself.

To inspect a PCAP from the command line:

```bash
     
tshark -r file.pcap    
     
```

### What is SMB?

**SMB (Server Message Block)** is the protocol Windows uses for file sharing across a network. When you access `\\server\share` or copy a file to a network drive, SMB is doing the work under the hood. It runs on **TCP port 445**.

**SMB3** adds encryption to SMB, meaning all file content is scrambled in transit. To read what was transferred you first need to decrypt the session — and that requires knowing the user's password.

### What is NTLMv2?

**NTLMv2** is Windows' challenge-response authentication protocol. When a user connects to an SMB share, the server sends a random challenge, and the client responds with a hash derived from the user's password. The exchange looks like this:

1. Client → Server: `NTLMSSP_NEGOTIATE`

2. Server → Client: `NTLMSSP_CHALLENGE` (server sends a random 8-byte nonce)

3. Client → Server: `NTLMSSP_AUTH` (client sends username + NTProofStr + NT Response)

The NTLMv2 hash can be extracted from this handshake and cracked offline using tools like **hashcat** — without ever needing to touch the server again.

### What is hashcat?

**hashcat** is a password cracking tool that takes a captured hash and tries to recover the original password by testing entries from a wordlist. Mode `-m 5600` targets NTLMv2 hashes. The most commonly used wordlist in CTFs is **rockyou.txt**, which contains over 14 million real-world leaked passwords.

### What is XOR encryption?

**XOR** (exclusive OR) is a simple bitwise operation used to encrypt data. To encrypt: `plaintext XOR key = ciphertext`. To decrypt: `ciphertext XOR key = plaintext`. The same operation both encrypts and decrypts. If you know the key (or can guess it), XOR is trivial to reverse. If a suspicious string appears in a binary, it might be the key itself.

## Solution

### Step 1 — Inspect the PCAP

Start by checking what protocols are present in the capture:

![Terminal session showing the solve](assets/file-transfer/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ tshark -r export.pcap -q -z io,phs 2>/dev/null    
===================================================================    
Protocol Hierarchy Statistics    
Filter:     
frame                                    frames:109 bytes:149217    
  eth                                    frames:109 bytes:149217    
    ip                                   frames:109 bytes:149217    
      tcp                                frames:109 bytes:149217    
        data                             frames:8 bytes:820    
        nbss                             frames:73 bytes:98897    
          smb                            frames:1 bytes:127    
          smb2                           frames:72 bytes:98770    
===================================================================    
     
```

Also check the TCP conversations:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ tshark -r export.pcap -q -z conv,tcp 2>/dev/null    
================================================================================    
TCP Conversations    
                                                           | Frames  Bytes |    
10.1.2.210:64628  <->  10.1.2.200:445       91 frames   147 kB    
10.1.2.210:64627  <->  10.1.2.211:55544     18 frames  1,384 bytes    
================================================================================    
     
```

Two connections: one is **SMB2 to port 445** (a file transfer), and the other is a **suspicious custom TCP connection to port 55544** — that second one is unusual.

### Step 2 — Attempt to export files from SMB

Try to export objects from the SMB stream:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ tshark -r export.pcap --export-objects smb,/tmp/smb_out 2>/dev/null    
ls: cannot access '/tmp/smb_out/': No such file or directory    
     
```

Nothing extracted. The SMB3 traffic is **encrypted** — visible in the packet list as `Encrypted SMB3`. To decrypt it, we need the user's password.

### Step 3 — Extract the NTLMv2 hash

The SMB session setup (frames 26–28) contains an NTLMv2 authentication handshake. Pull the required fields:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ tshark -r export.pcap -Y "ntlmssp" -V 2>/dev/null | \    
  grep -E "NTLM Server Challenge|NTProofStr|Username|Domain"    
     
  NTLM Server Challenge: a83c46425815db34    
  NTProofStr: e705d3efd451d9eff0b3005233f7b573    
  Domain name: IT640    
  Username: operator1    
     
```

Get the full NT Response:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ tshark -r export.pcap -Y "ntlmssp.auth.ntresponse" \    
  -T fields -e ntlmssp.auth.ntresponse 2>/dev/null    
     
e705d3efd451d9eff0b3005233f7b573010100000000000...    
     
```

Assemble the NTLMv2 hash in hashcat format (`user::``domain:challenge:NTProofStr:NTResponse_without_NTProofStr`):

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ echo 'operator1::IT640:a83c46425815db34:e705d3efd451d9ef...' > /tmp/ntlm.hash    
     
```

### Step 4 — Crack the hash

Run hashcat with rockyou.txt:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ hashcat -m 5600 /tmp/ntlm.hash /usr/share/wordlists/rockyou.txt --force 2>/dev/null    
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ hashcat -m 5600 /tmp/ntlm.hash --show 2>/dev/null    
OPERATOR1::IT640:a83c46425815db34:...:password    
     
```

The password is **`password`** — exactly the weak credential the challenge description was hinting at.

### Step 5 — Decrypt the SMB3 traffic and extract the file

Pass the cracked password to tshark as the NTLMSSP decryption key and export SMB objects:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ tshark -r export.pcap \    
  -o "ntlmssp.nt_password:password" \    
  --export-objects smb,/tmp/smb_dec 2>/dev/null    
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ ls -la /tmp/smb_dec/    
-rw-r--r-- 1 zham zham 128000 May  6 03:14 %5cDaVinci.exe    
     
```

The decrypted traffic reveals a 128 KB Windows executable — **DaVinci.exe** — being transferred over the network.

### Step 6 — Investigate the second connection (port 55544)

While the SMB session transferred the file, the other TCP connection to `10.1.2.211:55``544` carried a custom protocol with four commands: `CMD-SEQ-A`, `CMD-SEQ-B`, `CMD-SEQ-C`, and `CMD-SEQ-D`.

Extract the raw data:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ tshark -r export.pcap -Y "tcp.port==55544" -T fields -e data.data 2>/dev/null    
     
434d442d5345512d4104   ← CMD-SEQ-A\x04    
001b13000d7f4b4f7f...  ← encrypted response    
434d442d5345512d4204   ← CMD-SEQ-B\x04    
010a1552183b0d4d7d...  ← encrypted response    
434d442d5345512d4304   ← CMD-SEQ-C\x04    
160c1a1d59120c1e2c...  ← encrypted response    
434d442d5345512d4404   ← CMD-SEQ-D\x04    
040404                 ← end of session    
     
```

Each server response is XOR-encrypted. Running `strings` on DaVinci.exe reveals a suspicious embedded string:

```bash
     
sorry_im_not_the_flag_:)    
     
```

At first glance this looks like a troll — but in CTF reverse engineering, suspicious strings in a binary are often the XOR key itself.

### Step 7 — Decrypt the C2 responses

Use `sorry_im_not_the_flag``_:)` (24 bytes) as the repeating XOR key:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 << 'EOF'    
key = b"sorry_im_not_the_flag_:)"    
payloads = {    
    "A": bytes.fromhex("001b13000d7f4b4f7f4c..."),    
    "B": bytes.fromhex("010a1552183b0d4d7d26..."),    
    "C": bytes.fromhex("160c1a1d59120c1e2c4e..."),    
}    
for seq, data in payloads.items():    
    dec = bytes([b ^ key[i % len(key)] for i, b in enumerate(data)])    
    print(f"[{seq}]: {dec.decode('ascii', errors='replace')}")    
EOF    
     
[A]: start "" "C:\Program Files\DaVinci\latmove.bat"    
[B]: reg add "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" /V "DaVinci" /t REG_SZ /F /D "C:\Program Files\DaVinci\DaVinci.exe"    
[C]: echo Mess with the best, die like the rest >> C:\Users\Public\Desktop\pwnd.txt & echo jctf{Dah914znHQigIolS-j7xvL5XiYooM4Uce} >> C:\Users\Public\Desktop\pwnd.txt    
     
```

**Flag found in payload C.**

## Tools Used

| Tool | Purpose | Level |
|---|---|---|
| tshark | Inspect PCAP, extract fields, decrypt SMB3, export files | Medium |
| hashcat | Crack the NTLMv2 hash with rockyou.txt | Easy |
| strings | Find the hidden XOR key inside DaVinci.exe | Easy |
| python3 | XOR-decrypt the C2 command responses | Medium |

## Key Takeaways

- **Weak passwords break encryption** — SMB3 is strong encryption, but it's useless if the user's password is `password`. One cracked hash exposed the entire session.
- **Suspicious strings in binaries can be keys** — `sorry_im_not_the_flag``_:)` looked like a troll message, but it was the XOR key for the C2 protocol. Always test strings you find in a binary as potential keys.
- **Non-standard ports hide C2 traffic** — the attacker used port 55544 alongside the normal SMB traffic on port 445. Always check all conversations in a PCAP, not just the obvious ones.
- **The flag doesn't have to be in a file** — it was embedded inside an encrypted network command, several layers deep. Decrypting the session and then decrypting the protocol were both required.
- **Known-plaintext XOR cracking** — if you suspect XOR and have a candidate plaintext (like a known string in the binary), XOR it against the ciphertext to recover the key. This technique works without brute force.

## What Was Actually Happening?

This PCAP captured a full **intrusion chain** on a Windows network:

| Step | What Happened |
|---|---|
| Port 55544 | Attacker C2 server issued commands to DaVinci.exe |
| CMD-SEQ-A | Executed latmove.bat for lateral movement |
| CMD-SEQ-B | Installed persistence via Windows Registry Run key |
| CMD-SEQ-C | Wrote the flag to the victim's desktop (pwnd.txt) |
| Port 445 (SMB) | DaVinci.exe was delivered to the victim via SMB file transfer |

The attacker even left a message: *"Mess with the best, die like**the rest"* — a classic hacker quote.
