# Don't Mix Cookies

- **Category:** OSINT
- **Difficulty:** Easy
- **Points:** 202
- **Flag:** `cyberx{transfer-webapp.cn-northwest-1.on.amazonwebservices.com.cn}`

## Challenge

Find the longest entry in "the list which is used to prevent the mixing of cookies". If several entries tie, sort them alphabetically and join them with commas. The challenge was created on 27 July 2026 and uses version `e1b8....` of the list.

## Tools used

- GitHub: find the correct version of the list
- `curl`, `grep`, `awk` and `sort`: download the list and measure each entry

## Methodology

Identify the list from its description, find the version that matches the hint, then measure every entry in that version.

## Steps

### 1. Identify the list

The cookies are browser cookies. Browsers use the [Public Suffix List](https://publicsuffix.org) to stop a site from setting a cookie for a whole shared suffix, such as `com.cn`. The list is maintained on [GitHub](https://github.com/publicsuffix/list).

### 2. Find the correct version

Each version on GitHub has a commit hash, a unique ID made of the characters 0-9 and a-f. `e1b8` is the start of that hash.

Open the commit history on GitHub and use the date filter ("All time") to show [20 to 27 July 2026](https://github.com/publicsuffix/list/commits/main/?since=2026-07-20&until=2026-07-27), the week before the challenge was created. The newest commit, dated 25 July 2026, matches the hint: [`e1b8015c3b2f0f4f8c18659c2480fc1a22c07b20`](https://github.com/publicsuffix/list/commit/e1b8015c3b2f0f4f8c18659c2480fc1a22c07b20).

![GitHub commit history with e1b8015 at the top](../images/Dont_Mix_Cookies/Dont_Mix_Cookies_1_commit.png)

### 3. Download that version

On the commit page, click "Browse files", open `public_suffix_list.dat` and click "Raw". This gives the direct link to the file:

```bash
curl -s "https://raw.githubusercontent.com/publicsuffix/list/e1b8015c3b2f0f4f8c18659c2480fc1a22c07b20/public_suffix_list.dat" -o psl.dat
```

### 4. Find the longest entry

The file has 10,239 entries. This command skips comments and blank lines, measures each entry and shows the five longest:

```bash
grep -vE '^\s*(//|$)' psl.dat | awk '{print length($1), $1}' | sort -rn | head -5
```

The longest entry is `transfer-webapp.cn-northwest-1.on.amazonwebservices.com.cn` with 58 characters.

![The longest entry in the e1b8015 version of the list](../images/Dont_Mix_Cookies/Dont_Mix_Cookies_2_entry.png)

### 5. Check for a tie

The next longest entries have 57 characters, so there is only one answer.

## Flag

```text
cyberx{transfer-webapp.cn-northwest-1.on.amazonwebservices.com.cn}
```
