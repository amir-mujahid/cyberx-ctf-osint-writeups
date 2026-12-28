# Time to Fly!

- **Category:** OSINT
- **Difficulty:** Medium
- **Points:** 272
- **Flag:** `cyberx{WANGSIHYAO_NRT_TPE_16_G}`

## Challenge

Find the passenger's name, departure airport, arrival airport and assigned seat from a partly hidden boarding pass.

Flag format: `cyberx{PASSENGER_NAME_DEPARTURE_CODE_ARRIVAL_CODE_SEAT_ROW_SEAT_LETTER}`

Provided file: [`boarding_pass.jpg`](../challenge_files/Time_to_Fly/boarding_pass.jpg)

Hint: [Boarding Pass Barcodes Explained](https://www.desko.com/en/knowledge/boarding-pass-barcodes-explained-iata-bcbp-pdf417-aztec-and-qr-codes/)

## Tools used

- Web browser: read the hint page
- [zxing-cpp reader](https://zxing-cpp.github.io/zxing-cpp/demo/demo_reader.html): read the barcode

## Methodology

Some of the printed details are covered, but the barcode is not. A boarding pass barcode stores the same details, so reading it recovers the hidden information.

## Steps

### 1. Examine the boarding pass

Part of the name, the seat and the route are blurred or scribbled over. The barcode on the left side is fully visible.

![Boarding pass with the barcode uncovered](../images/Time_to_Fly/Time_to_Fly_1_boarding_pass.png)

### 2. Identify the barcode

The [hint page](https://www.desko.com/en/knowledge/boarding-pass-barcodes-explained-iata-bcbp-pdf417-aztec-and-qr-codes/) explains that boarding passes follow IATA BCBP, the airline standard for boarding pass barcodes. The data can be stored in a PDF417, Aztec or QR code. This one is a PDF417 barcode.

![The hint page](../images/Time_to_Fly/Time_to_Fly_2_hint_page.png)

### 3. Read the barcode

Open the [zxing-cpp reader](https://zxing-cpp.github.io/zxing-cpp/demo/demo_reader.html), a free and open source barcode reader that runs in the browser. Choose `boarding_pass.jpg` under "Image file". The page finds the PDF417 barcode and shows its text:

```text
M1WANG/SIHYAO         E5RUYUF NRTTPEJL 8663 001Y016G0057 348>3180 K4366BJL 01315825980012913163536830360 JL CX 1830035232          8
```

![Barcode text in the zxing-cpp reader](../images/Time_to_Fly/Time_to_Fly_3_barcode_output.png)

### 4. Split the text into fields

The standard stores the fields in a fixed order and length:

| Field | Raw value | Meaning |
|---|---|---|
| Passenger name | `WANG/SIHYAO` | Surname WANG, given name SIHYAO |
| Departure airport | `NRT` | Tokyo Narita |
| Arrival airport | `TPE` | Taipei Taoyuan |
| Flight | `JL 8663` | Japan Airlines 8663 |
| Date | `001` | Day 1 of the year (1 January) |
| Seat | `016G` | Row 16, seat G |
| Check-in sequence | `0057` | 57 |

### 5. Compare with the printed text

The visible text on the pass matches the barcode: `WANG/...YAO`, `JL 8663`, `01JAN2025`, seat letter `G` and `057`.

### 6. Build the flag

Write the name without the slash, the row without its leading zero and the seat as row and letter separated by an underscore.

| Part | Value |
|---|---|
| Passenger name | `WANGSIHYAO` |
| Departure code | `NRT` |
| Arrival code | `TPE` |
| Seat row | `16` |
| Seat letter | `G` |

## Flag

```text
cyberx{WANGSIHYAO_NRT_TPE_16_G}
```
