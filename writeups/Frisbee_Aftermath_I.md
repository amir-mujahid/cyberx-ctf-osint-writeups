# Frisbee Aftermath I

- **Category:** OSINT
- **Difficulty:** Medium
- **Points:** 100
- **Flag:** `cyberx{isthifar_tomyam_parit_raja}`

## Challenge

Find the name of the shop where the author's team ate after a frisbee tournament. Flag format: `cyberx{name_of_the_place}`.

Provided file: [`tasty_food.jpg`](../challenge_files/Frisbee_Aftermath_I/tasty_food.jpg)

![Photo provided with the challenge](../challenge_files/Frisbee_Aftermath_I/tasty_food.jpg)

## Tools used

- Google Drive: view the photo at full size
- Google Maps: search for the shop and check its gallery

## Methodology

Read the signs in the background of the photo, search for the name on Google Maps, then confirm the place with a nearby landmark and gallery photos.

## Steps

### 1. Open the photo at full size

The photo shows an empty table, so the clues are in the background. Open the photo at full size and zoom in.

### 2. Read the background

Two details are readable:

- A lit sign on the right reads "Isthifar Tomyam".
- The green canopy behind the shop reads "PETRONAS".

![Isthifar Tomyam sign in the photo](../images/Frisbee_Aftermath_I/Frisbee_Aftermath_I_1_sign.png)

![PETRONAS canopy in the photo](../images/Frisbee_Aftermath_I/Frisbee_Aftermath_I_2_petronas.png)

### 3. Search for the name

Searching "Isthifar Tomyam" on Google Maps gives one place: Isthifar Tomyam Parit Raja, 86400 Parit Raja, Johor, Malaysia.

![Isthifar Tomyam Parit Raja on Google Maps](../images/Frisbee_Aftermath_I/Frisbee_Aftermath_I_3_map.png)

### 4. Confirm the location

The sign has an arrow, so it could point to a different shop. Two details confirm that it belongs to this one:

- PETRONAS Parit Raja 1 is about 55 m from the restaurant, which matches the canopy in the photo.
- The restaurant's gallery shows the same marble-top tables, black plastic chairs and open metal-roof hall.

![Restaurant's gallery photo on Google Maps](../images/Frisbee_Aftermath_I/Frisbee_Aftermath_I_5_gallery.png)

### 5. Build the flag

Write the full Google Maps name in lowercase, with underscores between the words.

## Flag

```text
cyberx{isthifar_tomyam_parit_raja}
```
