# Silent Night

- **Category:** OSINT
- **Difficulty:** Medium
- **Points:** 275
- **Flag:** `cyberx{noelle_20261225_snowfall}`

## Challenge

A Christmas Eve show with a mystery artist was cancelled one day before. Rumours say that the performance still took place and that an unreleased track was recorded. Find the mystery artist, the actual performance date and the title of the unreleased track.

Flag format: `cyberx{artist_yyyymmdd_track}`, in lowercase.

Provided file: [`christmas_after_midnight.jpg`](../challenge_files/Silent_Night/christmas_after_midnight.jpg)

![Poster provided with the challenge](../challenge_files/Silent_Night/christmas_after_midnight.jpg)

## Tools used

- Sherlock: search for a username on many websites
- Instagram: view the organizer's profile
- Google Calendar and Google Drive: view the linked public files

## Methodology

Start from the username on the poster, find the organizer's account, then follow each public link until all three parts of the flag are found.

## Steps

### 1. Read the poster

The poster advertises "Christmas After Midnight", Session 007, on 24 December 2026. It does not name the artist, but it shows the organizer's username: `@afterhourscollective67`.

### 2. Search for the username

```bash
sherlock afterhourscollective67 --print-found --timeout 15
```

![Sherlock output](../images/Silent_Night/Silent_Night_6_sherlock.png)

Sherlock returns 14 results, many of which look like false positives. The [Instagram profile](https://www.instagram.com/afterhourscollective67/) belongs to Afterhours Collective.

### 3. Review the Instagram profile

A statement issued on 23 December says the 24 December session "will no longer proceed as a public event". The word "public" suggests that a private session may have taken place, which fits the rumours.

![Cancellation post](../images/Silent_Night/Silent_Night_1_cancelled_post.png)

The `Schedule` highlight contains a public Google Calendar ID:

```text
205d5c0aa423be73215d758078024a28abcd59703e8778cc2767dfb8bbcf16e6@group.calendar.google.com
```

![Calendar ID in the Schedule highlight](../images/Silent_Night/Silent_Night_2_calendar_id.png)

### 4. Open the calendar

Anyone with the ID can view a public calendar. Add the ID to the Google Calendar link, with `@` written as `%40`. The `dates` part at the end opens the calendar at December 2026:

```text
https://calendar.google.com/calendar/embed?src=205d5c0aa423be73215d758078024a28abcd59703e8778cc2767dfb8bbcf16e6%40group.calendar.google.com&dates=20261201/20261231
```

![Calendar for December 2026](../images/Silent_Night/Silent_Night_3_calendar.png)

Three events matter. Times are in Malaysia time (UTC+8):

| Event | Time | Description |
|---|---|---|
| Christmas After Midnight - CANCELLED | 24 Dec, 20:00-22:00 | Public performance cancelled |
| Studio Reservation | 25 Dec, 14:00-16:00 | Session 007. Private recording. No public admission. |
| Recording Review | 25 Dec, 19:00-20:00 | Contains a Google Drive link |

The actual performance took place on 25 December 2026.

### 5. Open the Google Drive folder

The Recording Review event links to a [public folder](https://drive.google.com/drive/folders/1xTBnZR_nTtxjUdmIAQHlYaLHdQy9QHhk) with three PDFs:

![The three PDFs in the Google Drive folder](../images/Silent_Night/Silent_Night_7_drive_folder.png)

| File | Finding |
|---|---|
| `Artist Booking.pdf` | Guest artist: Noelle. Status: Confirmed - private recording |
| `Final Recording Log.pdf` | 25 December 2026, 14:00-16:00 MYT. Track 03, Snowfall, is the only unreleased track |
| `Original Setlist.pdf` | Setlist for the cancelled 24 December show. It does not include Snowfall |

![Artist Booking.pdf](../images/Silent_Night/Silent_Night_4_artist_booking.png)

![Final Recording Log.pdf](../images/Silent_Night/Silent_Night_5_recording_log.png)

![Original Setlist.pdf](../images/Silent_Night/Silent_Night_8_original_setlist.png)

The recording log and the calendar give the same date and time.

### 6. Build the flag

| Part | Value |
|---|---|
| Artist | `noelle` |
| Date | `20261225` |
| Track | `snowfall` |

The poster date, 24 December, is a decoy because that show was cancelled.

## Flag

```text
cyberx{noelle_20261225_snowfall}
```
