# Not for Sale

- **Category:** OSINT
- **Difficulty:** Easy
- **Points:** 100
- **Flag:** `cyberx{1990_01159_t17s1.a}`

## Challenge

An antique listing was removed from an online marketplace because the object may be linked to an unsolved art theft in the United States. Using a redacted copy of the listing (`listing.png`), identify the object and find the year it was stolen, its FBI Reference Number and its museum Object Number. Flag format: `cyberx{year_reference_objectnumber}`, lowercase, keeping leading zeros and punctuation.

Provided file: [`listing.png`](../challenge_files/Not_for_Sale/listing.png)

![Listing provided with the challenge](../challenge_files/Not_for_Sale/listing.png)

## Tools used

- Google Drive: view the listing
- Web search: identify the theft and find the museum record
- FBI National Stolen Art File: find the reference number

## Methodology

Identify the object from its outline and description, then find it in the FBI's stolen art database and in the museum's collection records.

## Steps

### 1. Describe the object

The outline in the listing shows an eagle with spread wings on a base. The description says bronze, approx. 25 cm high, early 1800s, European antiques.

### 2. Identify the theft

The best-known unsolved art theft in the United States is the 1990 theft from the Isabella Stewart Gardner Museum in Boston. One of the stolen objects is a bronze Napoleonic eagle finial (the top of a flagpole), which matches the outline, material and period.

### 3. Find the year

The [FBI page about the theft](https://www.fbi.gov/wanted/seeking-info/stolen-museum-artwork) says that 13 works of art were stolen on March 18, **1990**.

![FBI page with the date of the theft](../images/Not_for_Sale/Not_for_Sale_2_fbi_theft.png)

### 4. Find the FBI Reference Number

The National Stolen Art File is the FBI's public database of stolen art. Its entry ["Bronze Finial in the Form of an Eagle"](https://artcrimes.fbi.gov/nsaf/bronze-finial-in-the-form-of-an-eagle) gives Reference Number **01159**. The height of 10 in (about 25 cm) and the period 1813-1814 match the listing.

![National Stolen Art File entry 01159](../images/Not_for_Sale/Not_for_Sale_3_fbi_reference.png)

### 5. Find the museum Object Number

The museum's record of the ["Eagle Finial"](https://gardnermuseum.emuseum.com/objects/5967/eagle-finial) gives accession number **T17s1.a**, which is the Object Number. It also lists the height as 25.4 cm (10 in), the date as 1813-1814 and the status "Stolen in 1990".

The number `T17s1.a-d` covers the whole set (finial, staff, flag and cravat), so it is not the answer.

![Museum record of the Eagle Finial](../images/Not_for_Sale/Not_for_Sale_1_museum_record.png)

### 6. Build the flag

Join the three values with underscores in lowercase and keep the leading zero and the full stop.

## Flag

```text
cyberx{1990_01159_t17s1.a}
```
