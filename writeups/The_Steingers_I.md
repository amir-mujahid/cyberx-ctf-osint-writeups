# The Steingers I

- **Category:** OSINT
- **Difficulty:** Easy
- **Points:** 150
- **Flag:** `cyberx{WHAT_IS_THIS_STEINGERBLUD_DOING}`

## Challenge

Find the YouTube channel, listen to the song lyrics and complete the flag `cyberx{WHAT_IS_THIS_XXXXXXXXXXXX_DOING}`. The description says that Green Day made a song for The Steingers, based on a movie.

## Tools used

- YouTube: find the channel and the song, then read its transcript and comments

## Methodology

Find the channel, pick the video that matches the clues, then use its captions and comments to find the missing word.

## Steps

### 1. Find the channel

Search YouTube for "The Steingers". The channel is [The Steingers](https://www.youtube.com/@thesteingers).

![YouTube search for The Steingers](../images/The_Steingers_I/The_Steingers_I_3_channel_search.png)

### 2. Find the song

The clues are a song, Green Day and a movie. In the channel's [Videos tab](https://www.youtube.com/@thesteingers/videos), ["The Steinger's Theme (From 'The Aternos Movie')"](https://www.youtube.com/watch?v=1onDCHNQjAg) matches the movie clue. Its description, "thank you green day", matches the Green Day clue.

![The song in the Videos tab](../images/The_Steingers_I/The_Steingers_I_4_videos_tab.png)

### 3. Find the lyric in the captions

The missing word is between "what is this" and "doing". Open the video, expand the description and click "Show transcript". The transcript lists the automatic captions with their times. It shows "What is this stinger blood doing" at 0:00, 0:10 and 2:15.

![Auto-captions](../images/The_Steingers_I/The_Steingers_I_1_captions.png)

### 4. Find the correct spelling

Automatic captions often mishear invented words. In the comments below the video, `@mahbubo_guy` gives the correct spelling: `STEINGERBLUD`. It has 12 letters, the same as the 12 `X` characters in the flag format.

![Comments with the correct spelling](../images/The_Steingers_I/The_Steingers_I_2_comment.png)

## Flag

```text
cyberx{WHAT_IS_THIS_STEINGERBLUD_DOING}
```
