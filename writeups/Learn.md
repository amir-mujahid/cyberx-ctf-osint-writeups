# Learn.

- **Category:** OSINT
- **Difficulty:** Hard
- **Points:** 510
- **Flag:** `cyberx{SEKOLAH_KEBANGSAAN_TAMAN_DAMANSARA_ALIFF}`

## Challenge

Find the full name of the place shown in the photo `place1.jpg`. The photo is covered with doodles and memes to defeat reverse image search.

Provided file: [`place1.jpg`](../challenge_files/Learn/place1.jpg)

![Photo provided with the challenge](../challenge_files/Learn/place1.jpg)

## Tools used

- Google Drive: view and zoom into the photo
- miniPaint: blur the doodles and memes
- Google Lens: reverse image search
- Google Search and Google Maps: confirm the place

## Methodology

Read the clues that are still visible, hide the doodles, run a reverse image search, then confirm the result with other sources.

## Steps

### 1. Identify the type of place

The photo shows a courtyard garden between multi-storey blocks with orange walls, white bands and brown pillars. Signs above the doors read `5 TEKUN` and `DEDIKASI`, which look like Malaysian class names. The place is a school in Malaysia.

### 2. Look for the school's name

A blue banner in the background has a partly covered name. It looks like `D'AGEF`, but searching for that gives nothing useful.

![Partly covered banner, enlarged](../images/Learn/Learn_1_banner.png)

### 3. Prepare the photo

The doodles and memes confuse reverse image search, so blur them. [miniPaint](https://viliusle.github.io/miniPaint/) is a free, open source photo editor that runs in the browser.

1. Open `place1.jpg` in miniPaint.
2. Choose the lasso tool. Set Type to Polygonal and Mode to Add.
3. Click around each doodle and meme, then press Enter to close the outline. Keep the outlines tight so that the building stays visible.

   ![Doodles and memes outlined in miniPaint](../images/Learn/Learn_6_minipaint.png)

4. Open Effects > Blur and Sharpen > Gaussian Blur and set the slider to 50, the maximum.
5. Save the photo with File > Export.

![Photo with the doodles and memes blurred](../images/Learn/Learn_4_cleaned_photo.png)

### 4. Run a reverse image search

Upload the blurred photo to Google Lens. It gives no exact match, but the first two similar photos come from the Facebook page "Eco Lestari SK Taman Damansara Aliff".

![Google Lens results with SK Taman Damansara Aliff](../images/Learn/Learn_5_lens.png)

The photos on that page show the same brown pillars, orange walls, white bands and garden layout.

![Challenge photo beside two photos from the Facebook page](../images/Learn/Learn_comparison.jpg)

### 5. Confirm with the banner

The banner text also fits `D'ALIFF`. A Google search shows that the school uses the nickname "D'Aliff" in its Eco Lestari Facebook posts.

![Google result with the nickname D'Aliff](../images/Learn/Learn_2_nickname.png)

### 6. Rule out the neighbouring school

Google Maps shows a primary school (SK) and a secondary school (SMK) named Taman Damansara Aliff in the same area of Johor Bahru. The nickname, the brown pillars and the Google Lens result all point to the SK.

### 7. Get the full name

Google Maps gives the full name: Sekolah Kebangsaan Taman Damansara Aliff.

![SK Taman Damansara Aliff on Google Maps](../images/Learn/Learn_3_map.png)

## Flag

```text
cyberx{SEKOLAH_KEBANGSAAN_TAMAN_DAMANSARA_ALIFF}
```
