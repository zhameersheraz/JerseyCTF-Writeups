# qaStaH nuq — Writeup

**Challenge:** qaStaH nuq  
**Category:** forensics  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 218  
**Challenge Author:** Rain  
**Writeup by:** zham  
**Flag:** jctf{Attack_The_Enterprise}  

---

## Description

The USS Enterprise is conducting an intelligence gathering mission near the neutral zone. During the mission, Spock intercepted some network traffic and handed you the resulting PCAP file for analysis. Upon preliminary examination Spock believes the Klingon Empire may be concealing encoded messages within otherwise routine network traffic. Your task is to analyze and uncover any hidden transmissions.

**Attachment:** `qaStaH_``nuq.pcap`

## Background Knowledge (Read This First!)

### What does "qaStaH nuq" mean?

**qaSt****aH** **nuq** is Klingon for *"What is happening?"* — a fitting name for a network forensics challenge where your job is to figure out exactly that. The Star Trek theme is purely flavor; the actual challenge is a PCAP analysis problem.

### What is cover traffic?

**Cove****r traffic** (also called noise traffic) is fake network activity deliberately generated to hide a real covert communication. An attacker might flood a capture with hundreds of meaningless TCP connection attempts so that a real exchange blends in and looks like just another packet. In CTF challenges, spotting the anomaly among the noise is the key skill.

A classic indicator of fake noise: many packets all with the **exact same size** and **zero data payload** — they exist only to fill the capture file.

### What is Base64?

**Base64** is an encoding scheme that converts binary or text data into a string using only printable ASCII characters (A–Z, a–z, 0–9, `+`, `/`). It is frequently used to safely transmit data over text-based protocols like HTTP. It is **not encryption** — anyone who sees it can decode it instantly.

You can always recognize Base64 by its character set and the optional `=` padding at the end.

To decode Base64 in Linux:

```bash
     
echo "aGVsbG8=" | base64 -d    
# Output: hello    
     
```

### What is HTTP?

**HTTP (****HyperText****Transfer Protocol)** is the protocol used to transfer web pages and files over a network. An HTTP response includes headers (like `Content-Type` and `Content-Disposition`) followed by the actual file data. The `Content-Disposition: a``ttachment; filename=flag.txt` header is a strong hint that the server is delivering a file — and that file might contain a flag.

## Solution

### Step 1 — Inspect the PCAP

Start by checking what protocols are present in the capture:

![Terminal session showing the solve](assets/qaStaH-nuq/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ tshark -r qaStaH_nuq.pcap -q -z io,phs 2>/dev/null    
===================================================================    
Protocol Hierarchy Statistics    
Filter:    
frame                                    frames:366 bytes:18033    
  raw    
    ip                                   frames:366 bytes:18033    
      tcp                                frames:310 bytes:16266    
        ssh                              frames:108 bytes:5616    
        data                             frames:99 bytes:5148    
        http                             frames:2 bytes:286    
          data-text-lines                frames:1 bytes:193    
      udp                                frames:6 bytes:367    
        dns                              frames:6 bytes:367    
      icmp                               frames:50 bytes:1400    
===================================================================    
     
```

The capture contains HTTP, DNS, ICMP, SSH, and a lot of raw TCP data — many different protocols mixed together.

### Step 2 — Identify the noise

Check TCP conversations:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ tshark -r qaStaH_nuq.pcap -q -z conv,tcp 2>/dev/null    
     
```

The output shows **200+ TCP conversations** — but nearly every single one has:

- Exactly **1 frame**
- Exactly **52 bytes**
- **0 bytes** in one direction
A real TCP connection requires at minimum a 3-way handshake (SYN → SYN-ACK → ACK). A single 52-byte packet with no response is just a bare SYN — no handshake completed, no data exchanged. These are all **fake noise packets** used to flood the capture and hide the real traffic.

Only a handful of conversations look different:

```bash
     
10.0.0.5:1234     <-> 192.168.1.10:80    3 frames  173 bytes    
172.166.1.12:80   <-> 10.5.0.5:1234      1 frame   193 bytes    
     
```

The conversation to **port 8****0** with actual data is the one worth investigating.

### Step 3 — Inspect the HTTP traffic

Filter for HTTP packets and look for interesting headers:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ tshark -r qaStaH_nuq.pcap -Y "http" -V 2>/dev/null | \    
  grep -E "GET|POST|Host|text|flag|jctf"    
     
    GET /plans.html HTTP/1.1\r\n    
    Host: klingon/empire.kl\r\n    
    Content-Type: text/plain\r\n    
    Content-Disposition: attachment; filename=flag.txt\r\n    
     
```

The client sent a `GET /plans.html` request to the host `klingon``/``empire.kl` — the Klingon Empire's server. The response came back with `Content-Disposition: attachment; filename=flag.txt`, meaning the server is delivering a file called `flag.txt`.

### Step 4 — Extract the file content

View the full HTTP response to get the file data:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ tshark -r qaStaH_nuq.pcap -Y "http" -V 2>/dev/null | tail -20    
     
    HTTP/1.1 200 OK\r\n    
    Content-Type: text/plain\r\n    
    Content-Length: 36\r\n    
    Content-Disposition: attachment; filename=flag.txt\r\n    
    \r\n    
    File Data: 36 bytes    
Line-based text data: text/plain (1 lines)    
    amN0ZntBdHRhY2tfVGhlX0VudGVycHJpc2V9    
     
```

The 36-byte file body is: `amN0ZntBdHRhY2tfVGhlX0VudGVycHJpc2V9`

That character set — all letters and numbers with no spaces — is a classic sign of **Base64 encoding**.

### Step 5 — Decode the flag

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ echo "amN0ZntBdHRhY2tfVGhlX0VudGVycHJpc2V9" | base64 -d    
jctf{Attack_The_Enterprise}    
     
```

The Klingons were transmitting their attack plans against the Enterprise — hidden inside what looked like routine network traffic.

## Tools Used

| Tool | Purpose | Level |
|---|---|---|
| tshark | Inspect PCAP protocols, conversations, and HTTP content | Medium |
| base64 -d | Decode the Base64-encoded flag from the HTTP response body | Easy |

## Key Takeaways

- **Noise traffic is a red flag, not a dead end** — hundreds of identical single-packet connections with no data are not real sessions. Spot the pattern, ignore the noise, and focus on what is different.
- **HTTP headers reveal everything** — `Content-Disposition: attachment; filename=flag.txt` tells you exactly what the server is sending before you even look at the body. Always read response headers carefully.
- **Base64 is not encryption** — it is just encoding. A string of letters and numbers with no spaces and a length divisible by 4 is almost always Base64. Always try decoding it.
- **Filter aggressively** — with 366 packets in this capture, the flag was in just 2 of them. Using `tshark``-Y "http"` cut the noise instantly and pointed directly at the answer.

## What Was Actually Happening?

The PCAP was constructed in three layers designed to confuse analysis:

| Layer | What It Was | Purpose |
|---|---|---|
| 200+ single-packet TCP connections | Fake SYN packets, all 52 bytes, no data | Noise to overwhelm analysis |
| 50 ICMP packets, 6 DNS queries, 108 SSH frames | Additional background noise | Make the capture look busy and normal |
| 1 HTTP exchange (10.0.0.5 → 192.168.1.10:80) | Real covert communication | Deliver the hidden message |

The real message was delivered as a `flag.txt` file over plain HTTP, with its content Base64-encoded — hidden in plain sight inside an HTTP response that looked like any other web request.
