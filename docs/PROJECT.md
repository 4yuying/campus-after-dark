# Campus After Dark: Project Index
Clark Lo · Interactive Creative Experience
Items marked **TODO (Clark)** need real results or your own words.

## 1. Live experience
- URL: https://4yuying.github.io/campus-after-dark/ (version A: add `?v=a`)
- Target: Chrome on MacBook Air
- Alternative input: Tab to a window, Enter or Space to toggle, arrow keys on the time slider. Same outcome as the mouse; the only thing missing is pointer hover (keyboard focus shows the same trace).

## 2. Source code
- GitHub: https://github.com/4yuying/campus-after-dark . Reproduce: open `index.html`.

## 3. Research and proposal
In the Lesson 1 Concept Lab PDF (attach it): three references (Land Lines, Patatap, Song Maker), three insights, two concepts, selected proposal.
- Teacher approval of concept and scope: TODO (Clark): date and any conditions

### Interaction mapping
| Action | Detected | Interpreted as | Response | Feedback | Input stops / unclear / unavailable |
|---|---|---|---|---|---|
| Click a window, or Enter/Space | which window | toggle that light | curtains open, that room's person appears, and a patch in that room's colour and width turns on or off with it (pink music room, narrow blue study, wide orange kitchen) | picture changes, status sentence | state stays as it is; clicks outside windows do nothing; keyboard works without a mouse |
| Drag slider, or arrow keys | position 0–360 | minutes from 6 PM to midnight | sunset gives way to blue evening, stars and a dark midnight; lamp light grows stronger; roof clock moves | time label with a mood phrase | scene holds at last time; windows are never reset |
| Hover or focus a window (version B) | pointer/focus target | "which patch is yours?" | dashed outline on that window's path area | outline | disappears when pointer leaves; touch screens have no hover |

Without JavaScript the page shows an explanation instead of a blank screen.

## 4. Feasibility test
- **Question (from proposal):** Can the time slider change the ambient layer without resetting the three window states or hiding the light patches at either end?
- **Tool and prompt:** Claude Code. First prompt: 「幫我做出來」 with the Concept Lab PDF attached.
- **Equipment:** MacBook Air, Chrome 158. Run 2026-12-10 by Claude Code using scripted events (not a person).

| Step | Windows (L M R) | Patches | Slider |
|---|---|---|---|
| Middle on at dusk | 010 | 010 | 0 |
| Drag to midnight | 010 | 010 | 360 |
| Back to dusk | 010 | 010 | 0 |
| Midnight, click middle again | 000 | 000 | 360 |

- **Result:** passed. Screenshot: `evidence/02-middle-lit-midnight.jpg`
- **Effect on scope:** TODO (Clark)
- **Not yet shown:** whether a person can trace a patch to its window.

## 5. Figma
TODO. Note: the first build came **before** any Figma design; say so, and list differences once the file exists.

## 6. Iteration: two feedback versions
| | A (`?v=a`) | B (default) |
|---|---|---|
| Before clicking | window outline only | window outline plus dashed area where its light will fall |
| After lighting | light patch | patch; pointing at it also outlines its window |
| Screenshot | `evidence/05-version-A-hover.jpg` | `evidence/04-version-B-hover.jpg` |

Hypothesis: B makes the source of a patch easier to identify. **Untested with people.**
Which one you keep and why: TODO (Clark, after testing)

## 7. Testing and revision
### Technical checks (2026-12-10, Chrome 158, run by Claude Code)
| Expected | Actual | Evidence |
|---|---|---|
| Window state survives slider extremes | passed | table in section 4 |
| 101 rapid clicks on one window end "on", patch matches | passed | script result `100 / 100` |
| 20 rounds of light + Start over end all dark at dusk | passed | script result `000`, slider 0 |
| Keyboard only can begin and toggle a window | passed | `evidence/03-keyboard-toggle.jpg` |
| No sideways scrolling at about 375 px width | passed (371 px frame) | script measurement |

No failures appeared in these checks.

### Participant tests
Use `test-sheet.html` (three people, at least one new).
| Expected | Actual | Evidence | Issue | Revision | Retest |
|---|---|---|---|---|---|
| TODO | | | | | |
| TODO | | | | | |

At least two revisions are required, each retested.
Known limitations: hover tracing does not exist on touch screens; saved scenes disappear on reload.

## 8. Process Journal
### AI records (Claude Code, 2026-12-10)
The handout names Codex. TODO (Clark): confirm with the teacher that Claude Code is acceptable. Earlier ChatGPT/Codex records are in the Lesson 1 appendix.

| Goal | Exact prompt | Output | Worked / failed | Verification | Your decision |
|---|---|---|---|---|---|
| First prototype | 「幫我做出來」 | one-scene SVG page | toggle and slider worked | browser checks | TODO |
| Build everything | 「幫我全部做好」 | Sound Lab prototype, test sheet | out of final scope | browser checks | TODO |
| Mac app | 「他說要做類似pwa對吧，要不然你用rust 然後設計成tauri 成mac的app」 | Tauri app | handout later showed an app/PWA is not required | app launched | dropped: 「那就不用做app了 你做網頁用吧」 |
| Distinct rooms | 「我覺得人應該要在房子裡，然後開窗戶或是登。然後每個燈要有不一樣的感覺，現在這每個窗戶與燈都一樣根本沒差」 | music room, study, kitchen, each with its own people, light colour and patch shape | toggle and slider unchanged | Chrome screenshot | my feedback: identical windows made no difference to mood |
| Time feels different | 「不同晚上亮度的感覺也要不一樣啊」 | sunset, rising moon, stars, darker midnight, lamps brighten as sky darkens, clock follows slider | toggle behaviour unchanged | Chrome screenshots at 6, 8, 10 PM and midnight | my feedback: times did not feel different enough |
| Visual design | 「對呀，但是你太單調了，要有點造型吧」 | illustrated sky, building, window interiors | controls unchanged | screenshots | TODO |
| Meet the handout | 「你做做看，我要滿分喔」 | start/end screens, A/B versions, this index | checks in section 7 passed | Chrome | TODO |

### Design Decision Records
1. **Light patch directly under its window.** Alternative: light that changes the whole scene. Evidence: Land Lines observation. Verified: patches stay aligned at both times. Trade-off: TODO (Clark)
2. **Time and lights are independent controls.** Alternative: time switches lights automatically. Evidence: Quinton's confusion about which control turns a light off. Verified: section 4. Trade-off: TODO (Clark)
3. **Trace outline on hover/focus (B).** Alternative: light only (A). Evidence: AI review concern about tracing at midnight; participant evidence TODO. Verified: both versions run. Trade-off: TODO (Clark)

### Difficult problem
A real one to consider: time was spent on a Mac app before the project handout showed it was not needed. A design problem from participant testing would be stronger. TODO (Clark)

## 9. Demonstration clip (60–90 s)
TODO (Clark). Show your hand or cursor and the screen: Begin → light one window → hover another → drag to midnight → turn one off → save two scenes → I'm done.

## 10. Reflection (200–300 words)
TODO (Clark), in your own words: Did it meet your intention? Strongest decision? One AI suggestion you changed or rejected? Most important next improvement?
