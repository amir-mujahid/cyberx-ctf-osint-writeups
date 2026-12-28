# See Light Years Ahead II

- **Category:** OSINT
- **Difficulty:** Medium
- **Points:** 150
- **Flag:** `cyberx{2026-199A_100532}`

## Challenge

Continue from See Light Years Ahead I. Find the COSPAR ID and NORAD ID of the space telescope NASA recently launched. Flag format: `cyberx{cospar-ID_noradID}`.

## Tools used

- Wikipedia: find the COSPAR ID
- CelesTrak satellite catalog: find the NORAD ID

## Methodology

Find the telescope's COSPAR ID, then use it to look up the NORAD ID in a public satellite catalog.

## Steps

### 1. Identify the telescope

The telescope from [part I](See_Light_Years_Ahead_I.md) is the Nancy Grace Roman Space Telescope, launched on 30 August 2026.

Two IDs are needed:

- **COSPAR ID:** the launch year, the launch number and a letter for each object from that launch
- **NORAD ID:** a catalog number for one object in orbit

### 2. Find the COSPAR ID

[Wikipedia](https://en.wikipedia.org/wiki/Nancy_Grace_Roman_Space_Telescope) lists the COSPAR ID as `2026-199A`.

![Wikipedia infobox for the telescope](../images/See_Light_Years_Ahead_II/See_Light_Years_Ahead_II_1_wikipedia.png)

### 3. Find the NORAD ID

The COSPAR ID without its last letter identifies the launch. Search [CelesTrak for launch `2026-199`](https://celestrak.org/satcat/table-satcat.php?INTDES=2026-199). It lists two objects:

| Object | COSPAR ID | NORAD ID | Type |
|---|---|---|---|
| NGRST | 2026-199A | 100532 | Payload |
| FALCON HEAVY R/B | 2026-199B | 100533 | Rocket body |

![CelesTrak results for launch 2026-199](../images/See_Light_Years_Ahead_II/See_Light_Years_Ahead_II_2_celestrak.png)

NGRST stands for Nancy Grace Roman Space Telescope, so the NORAD ID is `100532`. Wikipedia lists the same number.

### 4. Build the flag

Join the two IDs with an underscore.

## Flag

```text
cyberx{2026-199A_100532}
```
