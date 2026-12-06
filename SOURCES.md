# Sources for the Secret Santa name drawer

Checked on Mon 7 Dec 2026. The app makes no outside claims; these are the references for how it works. Nothing was copied: no code, tables, wording, images or logos.

## The draw (working with rules)

- Wikipedia, "Derangement": a shuffle where nobody ends up with their own item; for 4 people there are 9. https://en.wikipedia.org/wiki/Derangement
- Wikipedia, "Hall's marriage theorem": a fair matching exists unless some group can only choose from fewer options than there are people in the group. This is the "who is stuck" message. https://en.wikipedia.org/wiki/Hall%27s_marriage_theorem
- Wikipedia, "Matching (graph theory)", augmenting paths: swapping earlier picks to make room. https://en.wikipedia.org/wiki/Matching_%28graph_theory%29
- Wikipedia, "Fisher–Yates shuffle": the shuffle used, where every order is equally likely. https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle
- MDN Web Docs, "Crypto: getRandomValues() method": the browser's built-in secure random numbers. https://developer.mozilla.org/en-US/docs/Web/API/Crypto/getRandomValues

## The app's data and buttons

- MDN Web Docs, "Window: localStorage property": data saved in the browser for this page only. https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage
- MDN Web Docs, "Node: textContent property": unlike innerHTML, textContent does not parse its value as HTML. https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent
- MDN Web Docs, "Document: visibilitychange event": used to hide a showing name when the app is left. https://developer.mozilla.org/en-US/docs/Web/API/Document/visibilitychange_event
- W3C, Understanding WCAG 2.2, Success Criterion 2.5.5 "Target Size (Enhanced)": targets of at least 44 by 44 CSS pixels. https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced.html

## Notes

- Names in the video and tests (Ava, Ben, Chloe, Dan, Ella, Finn) are made up.
- No personal details are collected. Nothing is sent anywhere.
