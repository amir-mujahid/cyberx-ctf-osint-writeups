# Trust Me, It's Safe

- **Category:** OSINT
- **Difficulty:** Easy
- **Points:** 100
- **Flag:** `cyberx{wannacry_84c82835a5d21bbcf75a61706d8ab549}`

## Challenge

An employee downloaded a suspicious file disguised as a Windows update. Only its SHA-256 hash is left. Identify the malware family and the MD5 hash of the same file using public reports, without downloading or running the file. Flag format: `cyberx{malwarefamily_md5}`, lowercase with no spaces.

SHA-256:

```text
ed01ebfbc9eb5bbea545af4d01bf5f1071661840480439c6e5babe8e080e41aa
```

## Tools used

- Web search: find public reports for the hash
- ANY.RUN: read the malware analysis report

## Methodology

A hash works like a fingerprint for one exact file. Search for it to find public malware reports, which list the malware family and the file's other hashes.

## Steps

### 1. Search for the hash

The results include reports for the same file on several malware databases. MalwareBazaar describes it as a WannaCry sample. The search also returns ANY.RUN reports for this hash.

![Google results for the hash](../images/Trust_Me_Its_Safe/Trust_Me_Its_Safe_2_hash_search.png)

### 2. Open a public report

One of the [ANY.RUN reports](https://any.run/report/ed01ebfbc9eb5bbea545af4d01bf5f1071661840480439c6e5babe8e080e41aa/2e15cef8-06ce-4188-8c1e-5d008d42ff59) shows:

- **SHA-256:** the same as in the challenge
- **MD5:** `84C82835A5D21BBCF75A61706D8AB549`
- **Tags:** `ransomware`, `wannacry`, `wannacryptor`

![ANY.RUN report with the hashes and tags](../images/Trust_Me_Its_Safe/Trust_Me_Its_Safe_1_report.png)

### 3. Build the flag

Join the malware family and the MD5 hash with an underscore, in lowercase.

## Flag

```text
cyberx{wannacry_84c82835a5d21bbcf75a61706d8ab549}
```
