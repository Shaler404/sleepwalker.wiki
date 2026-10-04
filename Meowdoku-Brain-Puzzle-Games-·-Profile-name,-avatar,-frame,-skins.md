*A mirror of [`wiki/com.oakever.meowdoku/features/profile.md`](https://github.com/Shaler404/sleepwalker/blob/main/wiki/com.oakever.meowdoku/features/profile.md) in the repository. Edit it there through a pull request: changes made here are overwritten.*

# Profile (name, avatar, frame, skins)

A popup where the player sets how they appear: the name, the avatar picture, the avatar's frame, and the
skin of the cat placed on the board. The avatar and frame chosen here are the ones shown on Home and on the
[Fish leaderboard](Meowdoku-Brain-Puzzle-Games-·-Fish-leaderboard) [^s1].

## Why it appeared

Avatar button top-left of Home [^s1].

## Where to find it

On [Home](Meowdoku-Brain-Puzzle-Games-·-Home-screen), the avatar button top left opens the Profile popup [^s1].

![Home screen: the avatar button top left opens Profile](https://raw.githubusercontent.com/Shaler404/sleepwalker/main/wiki/com.oakever.meowdoku/img/20261003-profile-entry-ad85780f.webp) [^s2]
*Home screen: the avatar button top left opens Profile*

## What it looks like

![Profile popup: avatar, player name with pencil, tabs Skins/Avatar/Frame, Confirm](https://raw.githubusercontent.com/Shaler404/sleepwalker/main/wiki/com.oakever.meowdoku/img/20261003-profile-screen-84977b68.webp) [^s1]
*Profile: the current avatar in its frame, the name field with a pencil (blacked out: the account's name), the tabs Skins, Avatar, Frame, and Confirm*

At the top: the current avatar in its frame, and the player's name in a field with a pencil button. The
default name is a six-character code [^s1]. Below: three tabs and the orange Confirm button; a cross closes
the popup [^s5]. It opens on the Avatar tab [^s1].

## What you can do

| Tab or button | What it does |
|---|---|
| [Skins](#skins) | the cat skins: 1 owned, 7 locked |
| [Avatar](#avatar) | 8 avatar pictures, all selectable |
| [Frame](#frame) | avatar frames in sets; the Classic set in colours |

The pencil next to the name (to rename) and Confirm (to apply a choice) were not tapped.

### Skins

![1 cat skin owned, 7 silhouettes locked](https://raw.githubusercontent.com/Shaler404/sleepwalker/main/wiki/com.oakever.meowdoku/img/20261003-profile-tab-skins-94966b69.webp) [^s3]
*Skins tab: the black-and-white cat with a check mark, seven greyed silhouettes*

Eight slots: the black-and-white cat used on the board, owned and selected (check mark), and seven cat
silhouettes that are locked [^s3]. Tapping a locked silhouette showed nothing: no price, no condition
[^s6]. How they unlock is on [Cat skins](Meowdoku-Brain-Puzzle-Games-·-Cat-skins-7-locked).

### Avatar

![Profile: name, tabs Skins/Avatar/Frame, Confirm](https://raw.githubusercontent.com/Shaler404/sleepwalker/main/wiki/com.oakever.meowdoku/img/20261003-profile-tab-avatar-84977b68.webp) [^s1]
*Avatar tab: eight animal pictures, the corgi selected*

Eight pictures in two rows: a black-and-white cat, a panda, a corgi (selected), a crocodile, a chicken, a duck
in a cap, a lion, a calico cat [^s1]. None is locked [^s1].

### Frame

![Classic frames, more frame sets above (scrolls)](https://raw.githubusercontent.com/Shaler404/sleepwalker/main/wiki/com.oakever.meowdoku/img/20261003-profile-tab-frame-c1863e39.webp) [^s4]
*Frame tab: decorated frames at the top, the Classic set below with the red frame selected*

A scrolling list of frame sets. Above the "Classic" heading, a row of decorated frames (paws, bells, bows);
the Classic set holds plain frames in eight colours, the red one selected (the frame around the avatar on
Home) [^s4]. Whether the decorated frames are owned was not checked. The [Fish leaderboard](Meowdoku-Brain-Puzzle-Games-·-Fish-leaderboard)
rules name "exclusive frames" as a reward [^s7].

## How it works

- Choice of avatar and frame: all eight avatars and the Classic frames are open [^s1] [^s4].
- Skins: one of eight owned on this account [^s3].
- Nothing was changed or confirmed in this session.

Version 1.19.1.

## Cases

| Case | What was done | Result | Source |
|---|---|---|---|
| Profile popup: editable name, avatar, tabs Skins / Avatar / Frame, Confirm <!-- case:chk-screen --> | Opened from the avatar on Home, frame marked | ✅ | [^s1] |
| Why it appeared: the trigger that brought it up (the first launch, a level won, a threshold, a timer, a loss): a fact with its frame, or a hypothesis to test <!-- case:chk-appeared --> | The avatar button on Home | ✅ | [^s1] |
| Where to find it: the screen and the button that open it (mark --as entry --at X,Y) <!-- case:chk-entry --> | Avatar on Home tapped; frame marked | not verified | [^s2] |
| The progress: the bar, the album or the counter, what fills it and where it is now <!-- case:chk-progress --> | No progress bar or counter on the popup | not verified | [^s1] |
| The items: every set, skin or tier, which are owned and which are locked, with their condition <!-- case:chk-items --> | All three tabs opened: 8 avatars open, Classic frames open, 1 of 8 skins owned | not verified | [^s3] |
| How an item or a step is earned (wins, keys, a spin, a pack) <!-- case:chk-earn --> | A locked skin tapped: no condition shown | not verified | [^s6] |
| Using an item: equip a skin, open a chest, spin; what changes <!-- case:chk-use --> | Nothing selected or confirmed | not verified |  |
| Completing a set or the bar: the reward <!-- case:chk-complete --> | Not reached | not verified |  |

## Not verified

- Where to find it: whether another screen opens Profile <!-- case:chk-entry -->
- The progress: whether any counter tracks the collection <!-- case:chk-progress -->
- The items: which decorated frames are owned, and the unlock condition of each locked skin <!-- case:chk-items -->
- How a skin or a frame is earned (the leaderboard rules mention frames; Daily Challenge mentions a trial skin) <!-- case:chk-earn -->
- Using an item: choosing another avatar, frame or skin and Confirm; renaming with the pencil <!-- case:chk-use -->
- Completing a set: any reward <!-- case:chk-complete -->

[^s1]: session 20261003-200440-chrono-2FYKPJ, step 7 — [video at 1:41](https://youtu.be/Pqx4QY-FpBA?t=101)
[^s2]: session 20261003-200440-chrono-2FYKPJ, step 4 — [video at 1:15](https://youtu.be/Pqx4QY-FpBA?t=75)
[^s3]: session 20261003-200440-chrono-2FYKPJ, step 8 — [video at 1:49](https://youtu.be/Pqx4QY-FpBA?t=109)
[^s4]: session 20261003-200440-chrono-2FYKPJ, step 10 — [video at 2:04](https://youtu.be/Pqx4QY-FpBA?t=124)

[^s5]: session 20261003-200440-chrono-2FYKPJ, step 11 — [video at 2:13](https://youtu.be/Pqx4QY-FpBA?t=133)
[^s6]: session 20261003-200440-chrono-2FYKPJ, step 9 — [video at 1:57](https://youtu.be/Pqx4QY-FpBA?t=117)
[^s7]: session 20261003-200440-chrono-2FYKPJ, step 13 — [video at 2:26](https://youtu.be/Pqx4QY-FpBA?t=146)
