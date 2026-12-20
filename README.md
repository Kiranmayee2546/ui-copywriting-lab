# UI Copywriting Lab

A UI/UX internship project where I rewrite the text inside an app (buttons, errors, empty screens, notifications) to be clearer and friendlier. The example app is **QuickBite**, a made-up food delivery app.

## What is UI copywriting?
UI copywriting is the writing users see inside an app. Good copy is clear, short and tells people what to do next.

## Method
1. Made up a concept app, QuickBite.
2. Wrote 20 typical messages in the plain style many apps use (before).
3. Rewrote each one in a friendly tone using 6 rules (after).
4. Counted words before and after.
5. Drew before and after screens for three key moments.

## Before and After Screens
![Before and after screens](ui-designs/before-after-screens.png)

## A Few Rewrites
| Element | Before | After |
|---|---|---|
| Button | Proceed | Go to checkout |
| Button | Submit | Place order |
| Button | OK | Track my order |
| Button | Yes / No | Remove item / Keep item |
| Link | Click here | See today's offers |
| Error | Error 500: Request failed. | Something went wrong on our side. Please try again in a moment. |
| Error | Invalid input. | Please enter a 10-digit mobile number. |
| Error | Payment declined. | Your payment didn't go through. Check your card details or try another payment method. |

All 20 are in [`datasets/copy-rewrites.csv`](datasets/copy-rewrites.csv).

## 6 Rules for Better App Words
1. **Be clear:** say exactly what will happen.
2. **Sound human:** write the way a friendly person talks.
3. **Say what to do next:** tell users the next step.
4. **Use action words:** start buttons with a verb.
5. **Don't blame the user:** say "we" when the app is at fault.
6. **Cut the jargon:** replace codes and technical words with plain ones.

![Rules poster](posters/copywriting-rules-poster.png)

## Findings
- Average length: 3.0 words before, 7.8 words after. Good copy is not always shorter: error messages grew because they now explain what happened and what to do.
- Most common principles: Sound human (8 of 20) and Be clear (5 of 20).

![Word count chart](visuals/word-count-chart.png)

## Limits
The "before" texts are typical examples I wrote, not copied from a real app, and the rewrites have not been tested with real users.

## Repository Structure
| Folder | Contents |
|---|---|
| `images/` | QuickBite logo concept and app icon |
| `posters/` | 6 rules poster |
| `visuals/` | Word count chart and principles chart |
| `presentations/` | 8-slide presentation (PDF) |
| `datasets/` | All 20 before and after rewrites (CSV) |
| `research-materials/` | Voice and tone guide, method and limits |
| `ui-designs/` | Before and after screens |
| `reports/` | Final project report (PDF) |

## Tools Used
Python (charts and mockups), VS Code, GitHub

## Key Learnings
- Tell users what happened and what to do next.
- Start buttons with a verb.
- Never blame the user; say "we" when the app is at fault.
- Keep one friendly voice across the whole app.

## Author
K.Kiranmayee
B.Tech CSE, 3rd Year
UI/UX Design Internship
Intern ID - CIS1303
No.of weeks - 4 weeks (14 Dec 2026 to 11 Jan 2027)
Project name - UI copywriting lab
Project scope - Rewrite the text inside a concept food delivery app (QuickBite) to be clearer and friendlier. The scope covers 20 before and after rewrites of buttons, errors, empty screens and notifications, a voice and tone guide, before and after screens, a presentation and a final report.