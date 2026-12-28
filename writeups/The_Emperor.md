# The Emperor

- **Category:** OSINT
- **Difficulty:** Easy
- **Points:** 100
- **Flag:** `cyberx{napoleon_bonaparte}`

## Challenge

Identify the historical figure buried in the tomb shown in the attached photo (`mystery_tomb.png`). The clues are the nickname "Le Petit Caporal", a French quotation written to a general and a resting place beneath a golden dome. Flag format: `cyberx{first_name_last_name}`.

Provided file: [`mystery_tomb.png`](../challenge_files/The_Emperor/mystery_tomb.png)

## Tools used

- Google Drive: view the photo
- Web search: check the tomb and the quotation

## Methodology

Identify the person from the text clues, then confirm the answer with the photo and the quotation.

## Steps

### 1. Identify the nickname

"Le Petit Caporal" ("The Little Corporal") is a nickname of Napoleon Bonaparte. The title "The Emperor" and the golden dome also point to him.

### 2. Confirm the tomb

The photo shows a dark red sarcophagus with a scroll-shaped lid, in an open circular crypt under a painted dome. This matches [Napoleon's tomb](https://en.wikipedia.org/wiki/Napoleon%27s_tomb) in the Dôme des Invalides, part of Les Invalides in Paris, France.

![The challenge photo](../images/The_Emperor/The_Emperor_1_photo.png)

![Napoleon's tomb on Wikipedia](../images/The_Emperor/The_Emperor_2_napoleons_tomb.png)

### 3. Find who wrote the quotation

The challenge says the man in the tomb wrote these words to a general who believed his situation could not be overcome:

- **French:** "Ce n'est pas possible, m'écrivez-vous, cela n'est pas français."
- **English:** "It is not possible, you write to me; that is not French."

It means that "impossible" is not a French word. Finding the writer therefore gives the name.

[French Wikipedia](https://fr.wikipedia.org/wiki/Impossible_n%27est_pas_fran%C3%A7ais) has almost the same sentence. Napoleon wrote it in July 1813 to General Le Marois, who commanded Magdeburg and believed the city could not be held. This matches the challenge, so the quotation also points to Napoleon.

![French Wikipedia on the letter to General Le Marois](../images/The_Emperor/The_Emperor_3_quotation.png)

### 4. Build the flag

The nickname, the tomb and the quotation all lead to Napoleon Bonaparte. Write the name in lowercase with an underscore.

## Flag

```text
cyberx{napoleon_bonaparte}
```
