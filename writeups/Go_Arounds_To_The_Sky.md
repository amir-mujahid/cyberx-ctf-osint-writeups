# Go Arounds: To The Sky

- **Category:** OSINT
- **Difficulty:** Medium
- **Points:** 356
- **Flag:** `cyberx{NIS-PQ_1710_15636814}`

## Challenge

A fragment of a radio club's capture log (`data.txt`) contains a grid square, a description of a satellite pass and a two-line element set (TLE). Identify the satellite, the ground station and the observation that was graded "Good".

Flag format: `cyberx{SATNAME_STATIONID_OBSERVATIONID}`

Provided file: [`data.txt`](../challenge_files/Go_Arounds_To_The_Sky/data.txt)

```text
# capture-log fragment, recovered from a radio club's Raspberry Pi
# logged by : club station, grid KO33ov  (the callsign is shared with other stations on the network)
# when      : the first local evening after the element set below was issued (station clock = Minsk local time)
# pass      : came up from the south-south-east, climbed past 60 deg, went down due north
# verdict   : the only time that evening anyone graded this bird "Good" from that grid square
1 A1093U 26227CF  26347.14299812  .00007618  00000-0  37449-3 0  9992
2 A1093  97.4378  55.4176 0002518 212.8827 147.2251 15.18309962 10981
```

## Tools used

- [SatNOGS Network](https://network.satnogs.org) and its public API: stations and observations
- [SatNOGS DB](https://db.satnogs.org) and its public API: satellite names

## Methodology

Use each clue in the log as a filter. The grid square gives the station. The TLE gives the satellite and the date. The description of the pass gives the observation.

## Steps

### 1. Identify the platform

The log mentions a radio club, a ground station and a pass graded "Good". This matches SatNOGS, a public network of amateur satellite ground stations.

### 2. List the clues

| Clue in `data.txt` | What it gives |
|---|---|
| Grid KO33ov, shared callsign | The station |
| TLE (two lines of numbers) | The satellite and the date |
| "First local evening", Minsk time | The time window |
| Rose south-south-east, climbed past 60°, set due north, "Good" | The exact pass |

### 3. Read the TLE

A TLE describes a satellite's orbit in two lines of numbers. Two values are needed:

- **Catalog number:** `A1093`. The letter `A` stands for 10, so the number is 101093.
- **Date:** `26347.14299812`, which is day 347 of 2026 or 13 December 2026 at about 03:25 UTC.

The first local evening after that is 13 December 2026 in Minsk (UTC+3).

### 4. Identify the satellite

Type `101093` in the search box on [SatNOGS DB](https://db.satnogs.org). It opens the page for **NIS-PQ**.

![SatNOGS DB page for 101093](../images/Go_Arounds_To_The_Sky/Go_Arounds_To_The_Sky_1_satellite.png)

### 5. Identify the station

A grid square is a short code for a small area on the map. The public [station list](https://network.satnogs.org/api/stations/?format=json) shows every station on one page. Press Ctrl+F and search it for `KO33ov`. Only [station 1710](https://network.satnogs.org/stations/1710/) matches. Its callsign, EU1AEM, is also used by other stations, which matches the log.

![Station 1710 with QTH locator KO33ov](../images/Go_Arounds_To_The_Sky/Go_Arounds_To_The_Sky_2_station.png)

### 6. List the passes for that evening

Open the public [observation list](https://network.satnogs.org/api/observations/), click "Filters" and enter these values:

| Filter | Value | Reason |
|---|---|---|
| Ground station | `1710 - EU1AEM` | The station from step 5 |
| Norad ID | `101093` | The catalog number from step 3 |
| Start is greater than or equal to | `2026-12-13T13:00:00Z` | 16:00 in Minsk, before the evening |
| End is less than or equal to | `2026-12-13T22:30:00Z` | 01:30 in Minsk, after the evening |

This link applies the same filters:

```text
https://network.satnogs.org/api/observations/?format=json&ground_station=1710&norad_cat_id=101093&start=2026-12-13T13:00:00Z&end=2026-12-13T22:30:00Z
```

Two observations remain. Rise and set are compass directions in degrees, where 0° is north and 180° is south. Max elevation is the satellite's highest angle above the horizon:

| Observation | Start (UTC) | Rise | Max elevation | Set | Grade |
|---|---|---|---|---|---|
| [15633204](https://network.satnogs.org/api/observations/15633204/?format=json) | 17:55 | 70.3° | 9.9° | 10.0° | Bad |
| [**15636814**](https://network.satnogs.org/api/observations/15636814/?format=json) | 19:25 | 152.9° | 63.2° | 0.1° | Good |

The table values come from the fields highlighted in each record: `start`, `rise_azimuth`, `max_altitude`, `set_azimuth` and `status`.

![Public record of observation 15633204, graded bad](../images/Go_Arounds_To_The_Sky/Go_Arounds_To_The_Sky_4_bad_pass.png)

### 7. Match the pass to the description

Observation **15636814** rises in the south-south-east, climbs past 60°, sets due north and is graded Good. It started at 22:25 Minsk time and uses the same TLE as `data.txt`.

![Public record of observation 15636814](../images/Go_Arounds_To_The_Sky/Go_Arounds_To_The_Sky_3_observation.png)

### 8. Build the flag

Join the satellite name, station ID and observation ID with underscores.

## Flag

```text
cyberx{NIS-PQ_1710_15636814}
```
