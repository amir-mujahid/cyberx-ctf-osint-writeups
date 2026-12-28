# Frisbee Aftermath III

- **Category:** OSINT
- **Difficulty:** Expert
- **Points:** 600
- **Flag:** `cyberx{alpro_pharmacy_parit_raja_minute_consult}`

## Challenge

After leaving the restaurant from part I, the team continued straight ahead by bus. At 9:05 pm a member felt ill and they reached the nearest open pharmacy at 9:10 pm. The bus could turn left or right to get there. Find the exact name of the pharmacy as displayed online. Flag format: `cyberx{pharmacy_name}`, using only letters and `_`.

## Tools used

- Google Maps: search for pharmacies, compare opening hours and check directions

## Methodology

Start from the restaurant found in part I, work out the direction of travel, list the nearby pharmacies, then remove those already closed at 9:10 pm.

## Steps

### 1. List the conditions

The pharmacy must be:

- ahead of the restaurant in the direction of travel, including side streets
- about five minutes away
- open at 9:10 pm

### 2. Find the direction of travel

The restaurant from [part I](Frisbee_Aftermath_I.md), Isthifar Tomyam Parit Raja, is at `1.8613574, 103.1050904`, beside Jalan Kluang (Route 50). Vehicles drive on the left in Malaysia and the restaurant is on the northeast-bound side of the road. The bus was therefore travelling northeast, towards the centre of Parit Raja.

### 3. List the nearby pharmacies

Search Google Maps around the restaurant for "pharmacy" and for "farmasi":

```text
https://www.google.com/maps/search/pharmacy/@1.8613574,103.1050904,14z
https://www.google.com/maps/search/farmasi/@1.8613574,103.1050904,14z
```

![Google Maps results for pharmacy](../images/Frisbee_Aftermath_III/Frisbee_Aftermath_III_4_pharmacy_search.png)

### 4. Compare the closing times

The distances below are straight lines. To measure one, right-click the restaurant on Google Maps, choose "Measure distance" and click the other place.

| Pharmacy | Distance | Closes | Open at 9:10 pm |
|---|---|---|---|
| WELLMART PHARMACY | 0.45 km | 9 pm | No |
| ALPRO Pharmacy Parit Raja - Minute Consult | 0.80 km | 9:30 pm | Yes |
| Farmasi Murni @ Parit Raja | 1.05 km | 9 pm | No |
| Rite Aid Pharmacy PLT | 1.18 km | 9 pm | No |
| Guardian (Jalan Cempaka 2) | 1.21 km | 10 pm | Yes |

All five are northeast of the restaurant, in the direction of travel. WELLMART is closer, but it closes at 9 pm. ALPRO is the nearest pharmacy in the list that is still open.

Guardian Supermarket Target Parit Raja is slightly closer (0.73 km) and closes at 9:30 pm. It is not in the list because Google Maps shows it as a health and beauty shop, not a pharmacy.

![ALPRO opening hours](../images/Frisbee_Aftermath_III/Frisbee_Aftermath_III_1_alpro_hours.png)

### 5. Check the travel time

Google Maps shows 1.1 km and 3 minutes by car from the restaurant to ALPRO via Jalan Kluang. This fits leaving at 9:05 pm and arriving at 9:10 pm.

![Directions to ALPRO](../images/Frisbee_Aftermath_III/Frisbee_Aftermath_III_2_directions.png)

### 6. Build the flag

The name on Google Maps is "ALPRO Pharmacy Parit Raja - Minute Consult". Write it in lowercase and replace the spaces and the dash with single underscores.

## Flag

```text
cyberx{alpro_pharmacy_parit_raja_minute_consult}
```
