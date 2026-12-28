# Price of Silence

- **Category:** OSINT
- **Difficulty:** Expert
- **Points:** 1,100
- **Flag:** `cyberx{x5iksusahjppcaropzy3fl4uow7ftsacbpe3e2eaeqmyqjxemm4wttqd.onion}`

## Challenge

The only evidence is a screenshot, `evidence.png`, showing a preview of a PDF recovered from a ransomware leak. Identify the ransomware group and the victim, locate the leak site, then find the page used to verify access to the published data. Flag format: `cyberx{<domain name of the published data verification page>}`.

Provided file: [`evidence.png`](../challenge_files/Price_of_Silence/evidence.png)

## Tools used

- `file`, `exiftool`, `binwalk`, `zsteg` and `strings`: check the image for hidden data
- Web search: identify the author of the letter
- ransomware.live and ThreatCluster: public ransomware trackers
- Wayback Machine: view the archived PRIMES website
- Tor Browser: view the leak post and the verification page

## Methodology

Identify who wrote the document, work out which companies received it, match those companies against public ransomware trackers, then follow the leak post to its verification page.

## Steps

### 1. Read the evidence

The title bar shows the filename `20211124_Announcement.pdf`. The text is a letter from "PRIMES" about material shortages, longer lead times and a price increase.

![Evidence preview](../images/Price_of_Silence/Price_of_Silence_1_evidence.png)

### 2. Check the image for hidden data

Run these commands in the folder that contains `evidence.png`:

```bash
file evidence.png
exiftool evidence.png
binwalk evidence.png
zsteg -a evidence.png | head -40
strings -n 8 evidence.png | grep -iE 'http|cyberx|flag|drive|pdf|hint'
```

| Tool | What it checks | Result |
|---|---|---|
| `file` | The real file type | A normal PNG image, 771 x 730 |
| `exiftool` | Details saved with the image, such as author or comments | Only basic image details |
| `binwalk` | Other files inside the image | Only the PNG itself |
| `zsteg` | Data hidden in the pixels | No readable message in the first 40 lines |
| `strings` | Readable text, such as links or a flag | No match |

These checks found nothing hidden, so the letter is the only clue.

### 3. Identify the author

PRIMES GmbH is a German maker of laser beam measurement equipment. It is not listed as a victim on ransomware.live.

### 4. Identify possible victims

A price announcement is sent to customers and distributors, so the leak probably came from a company that received the letter. PRIMES makes laser equipment, so search ransomware.live for "laser". Three laser companies in the results are candidates: Laser Mechanisms, Evosys Laser and Dynamic Laser Solutions.

### 5. Match the victim to PRIMES

The letter is from November 2021, so open the PRIMES website from that month in the Wayback Machine and click "Worldwide". The [PRIMES distributor page](https://web.archive.org/web/20211127232338/https://www.primes.de/en/worldwide.html), archived on 27 November 2021, lists Laser Mechanisms as its distributor for the USA and Canada. The other two companies are not listed. The archive date is three days after the date in the filename.

### 6. Identify the ransomware group

The [Laser Mechanisms entry](https://www.ransomware.live/id/TGFzZXIgTWVjaGFuaXNtc0BxaWxpbg) in the ransomware.live results shows that the Qilin group claimed Laser Mechanisms on 2 December 2026.

### 7. Locate the leak post

Search for "Laser Mechanisms" in the [ThreatCluster victims list](https://threatcluster.io/dark-web/victims). The [page for Laser Mechanisms](https://threatcluster.io/dark-web/victim/laser-mechanisms-426be76c38677db5) gives the onion address of the Qilin post. An onion address opens only in Tor Browser. The post is marked "Publicated" and has a "Watch data" button.

![Qilin post for Laser Mechanisms](../images/Price_of_Silence/Price_of_Silence_2_leak_post.png)

### 8. Open the verification page

"Watch data" leads to a verification page on a different onion address. The ID in its address (`blogID`) is the same as the ID in the address of the leak post (`uuid`): `e80f5b9d-a890-40a2-aae9-4b9dc698274e`. The page therefore belongs to this victim.

![Verification page](../images/Price_of_Silence/Price_of_Silence_3_verification.png)

### 9. Confirm the victim

After verification, the site generates a link to the published files. The `Confidential` folder contains `20211124_Announcement.pdf` (323.9 KiB), the same filename as in the evidence.

![Matching filename](../images/Price_of_Silence/Price_of_Silence_4_filename_match.png)

### 10. Build the flag

The leak post, the verification page and the file link each use a different onion address. The challenge asks for the domain name of the verification page.

## Flag

```text
cyberx{x5iksusahjppcaropzy3fl4uow7ftsacbpe3e2eaeqmyqjxemm4wttqd.onion}
```
