# Frisbee Aftermath II

- **Category:** OSINT
- **Difficulty:** Medium
- **Points:** 100
- **Flag:** `cyberx{petronas}`

## Challenge

Find the gas station nearest to the restaurant from Frisbee Aftermath I. Flag format: `cyberx{common_name_of_the_gas_station}`, for example `cyberx{shell}`.

## Tools used

- Google Maps: find and compare nearby gas stations

## Methodology

Start from the restaurant found in part I, then compare the distance to each gas station around it.

## Steps

### 1. Start from the restaurant

The restaurant from [part I](Frisbee_Aftermath_I.md) is Isthifar Tomyam Parit Raja, 86400 Parit Raja, Johor, Malaysia. The part I photo shows a PETRONAS canopy directly behind it.

### 2. Compare the nearby stations

Searching "petrol station" around the restaurant on Google Maps shows several stations. The distances below are straight lines. To measure one, right-click the restaurant on Google Maps, choose "Measure distance" and click the other place.

| Station | Distance |
|---|---|
| PETRONAS Parit Raja 1 | about 55 m |
| PETRONAS - Pekan Parit Raja | about 575 m |
| Petron Parit Raja 2 | about 1.1 km |
| Shell | about 1.3 km |

PETRONAS Parit Raja 1 is the nearest.

![Petrol stations in Parit Raja on Google Maps](../images/Frisbee_Aftermath_II/Frisbee_Aftermath_II_1_petrol_stations.png)

### 3. Build the flag

The format asks for the common name, so only the brand name is used.

## Flag

```text
cyberx{petronas}
```
