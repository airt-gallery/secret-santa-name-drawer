# Secret Santa name drawer

A free, offline Secret Santa name drawer for one phone passed around the room. Type in the names, add optional "can't draw" pairs (for example couples), and draw. Nobody draws themselves, no pair draws each other, and each person sees only their own person.

Built by MSTR BLDR on **AiRT Official**, to teach working with rules (constraints).

## What it does

- **Who's in?** Add 3 to 30 names (up to 30 characters each). A name that's already in, in any mix of capitals, is refused, so add a surname or initial to tell people apart.
- **Can't-draw pairs (optional).** Pick two names. A pair works both ways: neither draws the other.
- **Draw names.** The whole draw is done at once, in secret, so it can never get stuck halfway like the last name in a hat.
- **When the rules can't work,** it says who is stuck and why, in plain words, for example: "Ben and Chloe can only draw from 1 person between them (Ava), so there's no fair draw. Remove a can't-draw pair, or add another name."
- **Pass the phone.** Each person taps their own name. A full-screen cover asks "Is this Ava holding the phone?", then shows "Ava, you're buying a present for ..." until they tap **Hide it and pass the phone**. If the app is left or the phone is locked while a name is showing, it hides itself.
- **Who has looked** is shown ("2 of 6 have looked"), but never who drew who. Looking again needs a second tap.
- **Start a new draw** (keeps names and pairs) and **Clear everything** each need two taps, and disarm after 5 seconds.
- Saved in this browser only (key `secret-santa-name-drawer-data`). Works offline. One file, plain HTML, CSS and JavaScript. No libraries, web fonts, pictures, logos, trackers or Ai features. Anything you type is shown as plain text.

The draw is kept in this browser so it survives a reload. It isn't locked away, so the organiser keeps the phone between turns. It's for friendly family fun.

## Working with rules (today's skill)

- **A list of who each person may draw:** everyone except themselves and their can't-draw partners.
- **Shuffle and check:** shuffle everyone and check every rule; if a rule is broken, shuffle again. Every fair draw is equally likely.
- **When the rules are tight:** match people one at a time, and when someone has no one left, swap an earlier pick to make room (a matching method often called augmenting paths). This always finds a fair draw if one exists.
- **When no fair draw exists:** the matching leaves behind a group of people who can only draw from fewer people than there are in the group (two people who can only draw one person, say). That group is named in the message, so you know which pair to remove.
- **Random numbers** come from the browser's built-in secure random (`crypto.getRandomValues`).

## How it was tested

Checked in headless Chrome with the internet blocked (80 automated checks, all pass). 3,000 random cases from 3 to 30 names, with no pairs up to nearly everyone paired: nobody ever drew themselves, no pair ever drew each other, every result was a full draw, and the app said "impossible" exactly when a separate Python check (every possible draw for small groups, a matching check for bigger ones) said so. Every "impossible" message named a group that really can't work. A very tight case (30 names, each allowed only a neighbour) still solved. Fairness: with 4 names, all 9 possible draws came up about equally often in 18,000 draws (and all 4 with two couples). Also checked: adding names with the button and Enter, doubles and empty names refused, the 30-name limit, pairs added and removed (and removed with their name), fewer than 3 names, the full pass-the-phone flow (cover over the whole screen, "Not me" doesn't count, the right person shown, name wiped when hidden, hiding when the app is left, looking again needs two taps, "Everyone has their person"), saved after a reload, the two-tap new draw and clear and their 5-second disarm, odd names (like `<img ...>`, `<script>`, quotes, emoji and right-to-left text) shown as plain text, odd or broken saved data falling back safely, every visible button and field at least 44 px, no sideways scroll at 320 px, 390 px and 1280 px, no console errors and no network requests.

## How to run

**Use it free:** https://airt-gallery.github.io/secret-santa-name-drawer/

Or run it locally:

1. Download `index.html`.
2. Open it in any modern browser, on your phone or computer.
3. On a phone, use the browser's "Add to Home Screen" so it opens like an app.

## The ASTARR prompt used

PROBLEM: Every year we do Secret Santa with names in a hat, and someone always draws themselves or their own partner, so we have to start again. I'd love to do the draw on one phone, passed around the room.

ASTARR PROMPT

ACT AS: A friendly Australian app builder who is good at fair draws and explains the logic in plain words.

SPECIFIC TOPIC: A Secret Santa name drawer for a family or a group of friends at Christmas, on one phone passed around the room. Nobody draws themselves, and some pairs, like couples, can't draw each other.

ACTIONS: Let me type in the names and add optional "can't draw" pairs that work both ways. Do the whole draw at once, so it never gets stuck halfway. If the rules make a draw impossible, say who is stuck and why, in plain words. Then let each person tap their own name, check it's really them, see who they're buying for, and hide it before passing the phone on. Show who has looked, but never who drew who. Add a "new draw" and a "clear everything" that each need two taps. Then test it: lots of random draws, impossible rules, odd names and a reload.

RESULT&RULES: I want one mobile web page with big buttons, saved on this phone only. No connections to the internet or Ai tools, and no outside fonts, pictures or logos. Plain summery colours. Show anything I type as plain text. Australian English, family-friendly, no personal details.

ASTARR = Act As, Specific Topic, Actions, Result, Rules.

## Licence

Code and wording: MIT. See [LICENSE](LICENSE).

---
Sponsored by BizWithAi.ai, your Ai solutions partner.
