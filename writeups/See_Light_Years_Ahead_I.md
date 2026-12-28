# See Light Years Ahead I

- **Category:** OSINT
- **Difficulty:** Easy
- **Points:** 88
- **Flag:** `cyberx{nancy_grace_roman_space_telescope}`

## Challenge

Find the name of the telescope NASA recently launched, described as far more capable than previous ones.

## Tools used

- Web search: find the launch and confirm it

## Methodology

Search for NASA's most recent space telescope launch, then confirm it with two sources.

## Steps

### 1. Search for the launch

Search the web for NASA's 2026 space telescope launch. [NASA](https://www.nasa.gov/news-release/nasas-dark-universe-seeking-nancy-grace-roman-space-telescope-launches/) and [NPR](https://www.npr.org/2026/08/30/nx-s1-5948814/launch-nancy-grace-roman-space-telescope) both report that the Nancy Grace Roman Space Telescope launched on August 30, 2026, on a SpaceX Falcon Heavy from Kennedy Space Center.

![NASA news release dated 30 August 2026](../images/See_Light_Years_Ahead_I/See_Light_Years_Ahead_I_1_nasa.png)

![NPR report on the launch](../images/See_Light_Years_Ahead_I/See_Light_Years_Ahead_I_2_npr.png)

### 2. Compare with the description

It is NASA's newest space telescope, following Hubble and James Webb. This fits "far more capable than the previous ones".

### 3. Build the flag

Write the official name in lowercase, with underscores between the words.

## Flag

```text
cyberx{nancy_grace_roman_space_telescope}
```
