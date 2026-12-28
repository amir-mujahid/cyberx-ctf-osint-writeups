# Lost in Orbit

- **Category:** OSINT
- **Difficulty:** Medium
- **Points:** 150
- **Flag:** `cyberx{COSMOS_2455}`

## Challenge

Find the hidden NORAD Catalog Number in the image, identify the satellite and submit its official name.

Provided file: [`lost_in_orbit.jpeg`](../challenge_files/Lost_in_Orbit/lost_in_orbit.jpeg)

## Tools used

- Calculator in programmer mode: convert hexadecimal to decimal
- N2YO and CelesTrak: look up the satellite

## Methodology

Find the encoded value in the image, decode it, then look up the number in public satellite databases.

## Steps

### 1. Identify the clues

A NORAD Catalog Number identifies one object in orbit. The image shows only its first digit, but it also contains an encoded value:

| Clue | Meaning |
|---|---|
| `NORAD ID: 3****` | A five-digit number that starts with 3 |
| `HEX_DUMP: 8C FF` | The encoded value |
| `BASE 16` | How to decode it |

`8C FF` and `BASE 16` each appear twice, while most of the other small text is unreadable.

![The challenge image](../images/Lost_in_Orbit/Lost_in_Orbit_1_image.png)

### 2. Decode the value

Base 16 is hexadecimal, a number system that uses the digits 0-9 and the letters A-F (10 to 15). Convert `8CFF` to decimal:

| Digit | Value | Multiplied by | Result |
|---|---|---|---|
| 8 | 8 | 4096 | 32768 |
| C | 12 | 256 | 3072 |
| F | 15 | 16 | 240 |
| F | 15 | 1 | 15 |
| | | **Total** | **36095** |

`36095` has five digits and starts with 3, so it fits the hint.

### 3. Look up the satellite

[N2YO](https://www.n2yo.com/satellite/?s=36095) and [CelesTrak](https://celestrak.org/satcat/table-satcat.php?CATNR=36095) give the same result:

| Field | Value |
|---|---|
| Name | COSMOS 2455 |
| NORAD ID | 36095 |
| International code | 2009-063A |
| Launch date | November 20, 2009 |

![N2YO page for NORAD ID 36095](../images/Lost_in_Orbit/Lost_in_Orbit_2_n2yo.png)

![CelesTrak result for 36095](../images/Lost_in_Orbit/Lost_in_Orbit_3_celestrak.png)

### 4. Compare with the other clues

The image labels the target "SIGINT ASSET" (signals intelligence). N2YO describes COSMOS 2455 as a possible electronic intelligence mission, which matches.

The orbit values in the image (97.4 degrees, 421 x 498 km) do not match the catalog (67.15 degrees, 898 x 910 km). The challenge asks for the satellite with the hidden NORAD number, so the number decides the answer.

## Flag

```text
cyberx{COSMOS_2455}
```
