# Johor Glazer

- **Category:** OSINT
- **Difficulty:** Medium
- **Points:** 100
- **Flag:** `cyberx{jalan_bukit_meldrum}`

## Challenge

Identify where a photo of Johor was taken and submit the nearest street name in small letters. The author took the photo when walking out of a place after "a great meal".

Provided file: [`beautiful_view_1.jpg`](../challenge_files/Johor_Glazer/beautiful_view_1.jpg)

![Photo provided with the challenge](../challenge_files/Johor_Glazer/beautiful_view_1.jpg)

## Tools used

- Web search: identify the sign
- Google Maps: match the surrounding buildings
- OpenStreetMap: find the restaurant and measure the distance to each street

## Methodology

Identify the landmarks in the photo, work out which side the camera was on, then use map data to find the nearest street.

## Steps

### 1. Identify the main landmark

The photo shows large white letters and a red heart. The letters read backwards, so this is the "I love Johor Bahru" sign seen from behind. [Trip.com](https://uk.trip.com/travel-guide/attraction/johor-bahru/i-love-johor-bahru-sign-142868127/) lists the sign at Jalan Tanjung Puteri and its photo also shows the sign from behind.

![Trip.com listing with the address of the sign](../images/Johor_Glazer/Johor_Glazer_1_sign_listing.png)

### 2. Confirm the area

The elevated walkway behind the sign matches the JB Sentral - R&F Mall link bridge. The towers behind it match R&F Princess Cove.

![R&F link bridge on Google Maps](../images/Johor_Glazer/Johor_Glazer_2_link_bridge.png)

### 3. Find the camera position

The challenge asks for the street nearest to the camera, not to the sign. The sign is seen from behind, so the camera was on the inland side of the road, opposite R&F.

The grey building with blue glass on the left matches the position of the Grand BlueWave Hotel, at 9R, Jalan Bukit Meldrum. Google Maps lists it as "GBW Hotel".

![Grand BlueWave Hotel on Google Maps](../images/Johor_Glazer/Johor_Glazer_3_hotel.png)

### 4. Find the restaurant

The author had just walked out after a meal, so the camera was next to a restaurant. The photo also shows outdoor restaurant seating. On [OpenStreetMap](https://www.openstreetmap.org/#map=19/1.46026/103.76826), zoom in beside the Grand BlueWave Hotel. To see the name of a restaurant icon, click the "?" button and then the icon. This shows [Restaurant Fayyad 24jam](https://www.openstreetmap.org/node/12390593032) on that side of the road, about 80 m from the hotel, at 1.46026, 103.76826.

![Restaurant Fayyad 24jam beside Jalan Bukit Meldrum on OpenStreetMap](../images/Johor_Glazer/Johor_Glazer_4_restaurant.png)

### 5. Measure the nearest street

Several small streets are close together here. These distances from the restaurant are calculated from OpenStreetMap data:

| Street | Distance |
|---|---|
| Jalan Bukit Meldrum | about 10 m |
| Jalan Ismail Sultan | about 30 m |
| Jalan Lepas | about 31 m |

The nearest street is Jalan Bukit Meldrum.

## Flag

```text
cyberx{jalan_bukit_meldrum}
```
