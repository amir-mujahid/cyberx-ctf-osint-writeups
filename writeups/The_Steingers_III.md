# The Steingers III

- **Category:** OSINT
- **Difficulty:** Hard
- **Points:** 350
- **Flag:** `cyberx{X_Nerk}`

## Challenge

One member of The Steingers used to make Roblox games and had more than 15 of them. Find that member's exact Roblox username.

## Tools used

- YouTube: view the group's videos, descriptions and comments
- Roblox: view player profiles and count the games on each account

## Methodology

Identify the group members, collect the Roblox usernames visible in their videos, then compare the number of public games on each account.

## Steps

### 1. Identify the members

The channel description of [The Steingers](https://www.youtube.com/@thesteingers) names four members: musyrifo, mahbubo, xnerk and pea.

![Channel description with the members](../images/The_Steingers_III/The_Steingers_III_2_members.png)

### 2. Collect the Roblox usernames

Usernames appear on screen during a game, so check the Roblox videos on the group's channel and on the members' own channels.

On the group's channel, ["PLAYING GOLF with the STEINGERS (IN ROBLOX)"](https://www.youtube.com/watch?v=Ron6zEMRMQY) shows `musyrifo`, `X_Nerk` and `Guy (@RBXGamerzs)` in the chat and scoreboard.

![In-game chat with musyrifo, X_Nerk and Guy](../images/The_Steingers_III/The_Steingers_III_3_golf_chat.png)

The member xnerk comments under [the group's song](https://www.youtube.com/watch?v=1onDCHNQjAg) as `@xnerk`. Clicking that name opens the channel [XNerk](https://www.youtube.com/@xnerk). Its video ["Roblox Gmod Map immortal"](https://www.youtube.com/watch?v=IPf0kkpIYHQ) has a comment by XNerk saying to analyze the video. The only username visible in it is `oomktty`.

![The comment by XNerk](../images/The_Steingers_III/The_Steingers_III_5_comment.png)

![The name oomktty in the video](../images/The_Steingers_III/The_Steingers_III_4_oomktty.png)

This gives four candidates: `musyrifo`, `X_Nerk`, `RBXGamerzs` and `oomktty`.

### 3. Count the games on each account

A Roblox profile shows an account's games in its "Games" section. Open each profile with this address, changing the username at the end:

```text
https://www.roblox.com/users/profile?username=X_Nerk
```

Use the arrow beside the games to see them all, then count them:

| Username | Games on the profile |
|---|---|
| `X_Nerk` | 30 |
| `musyrifo` | 4 |
| `RBXGamerzs` | 1 |
| `oomktty` | 0 |

![All 30 games on the X_Nerk profile, five pages joined](../images/The_Steingers_III/The_Steingers_III_1_games.png)

![The four games on the musyrifo profile](../images/The_Steingers_III/The_Steingers_III_6_game_counts.png)

Only `X_Nerk` has more than 15 games. The username also matches the member name xnerk.

## Flag

```text
cyberx{X_Nerk}
```
