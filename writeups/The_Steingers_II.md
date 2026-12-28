# The Steingers II

- **Category:** OSINT
- **Difficulty:** Easy
- **Points:** 100
- **Flag:** `cyberx{SMKBBU}`

## Challenge

Find out where the people behind the channel studied, then find the flag. Hint in the description: "Check every corner".

## Tools used

- YouTube: view the channel's posts and comments
- Wikipedia: identify the school

## Methodology

Look for school information in the channel's public content, confirm the school, then search the same content for the flag.

## Steps

### 1. Open the channel

The channel from [part I](The_Steingers_I.md) is [The Steingers](https://www.youtube.com/@thesteingers).

![The Steingers channel page](../images/The_Steingers_II/The_Steingers_II_5_channel.png)

### 2. Check the Posts tab

The hint says "Check every corner", so look beyond the videos. A [post](https://www.youtube.com/post/UgkxoXzrSOq7sKzQcsKa5JC_WBEIxkWVm0Fq) describes an "SMKBBU Replica in Minecraft Project". It lists Musyrifo and XNerk as ex-students and Mahbubo as a current student.

![The SMKBBU post by The Steingers](../images/The_Steingers_II/The_Steingers_II_1_post.png)

### 3. Identify the school

Wikipedia lists SMKBBU as the abbreviation of SMK Bandar Baru UDA, a secondary school in Johor Bahru, Malaysia.

![Wikipedia search for SMKBBU](../images/The_Steingers_II/The_Steingers_II_2_wikipedia.png)

A photo in the post shows the school hall. The readable part of its sign, "SMK BANDAR BAR...", matches the name.

![School hall in the post, enlarged](../images/The_Steingers_II/The_Steingers_II_4_school_sign.png)

### 4. Open the comment replies

YouTube collapses replies, so expand them all. Under the comment by `@mahbubo_guy`, the channel's own account `@thesteingers` replied with the flag.

![The reply that contains the flag](../images/The_Steingers_II/The_Steingers_II_3_flag_reply.png)

## Flag

```text
cyberx{SMKBBU}
```
