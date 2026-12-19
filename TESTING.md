# Testing and validation

## Objectives and environment

Checks covered rendering, interaction state, responsive sizing, accessibility behavior and static hosting. Browser checks used the ChatGPT in-app browser against a local Python HTTP server. JavaScript logic checks used Node.js 24.14.1 with a simulated DOM and browser APIs. The downloaded vCard was inspected as bytes.

## Results

| Test ID | Feature | Test scenario | Expected result | Actual result | Status |
| --- | --- | --- | --- | --- | --- |
| F01 | Rendering | Load local HTTP page | Profile and controls appear | Profile, three tabs, contact actions and demo rendered | Pass |
| F02 | Theme | Switch to light and dark | Colors and button label change | Both states displayed | Pass |
| F03 | Theme | Refresh after selecting dark | Dark preference restored | Dark mode remained active | Pass |
| F04 | Theme | Simulate system preference and storage failure | Correct initial theme and usable toggle | Node simulation passed, including system changes | Pass (simulation) |
| F05 | Skills | Select React.js | Eventora contribution and URL | Eventora shown with supplied URL | Pass |
| F06 | Skills | Select Node.js | RideX contribution and URL | Corrected RideX URL shown | Pass |
| F07 | Skills | Select MongoDB | Eventora data contribution | Expected contribution and URL shown | Pass |
| F08 | Links | Inspect GitHub link | Supplied profile URL | Correct href in browser | Pass (href only) |
| F09 | Inventory | Reserve five tickets | Available 0, reserved 5, reservation disabled | Sold-out state and disabled button displayed | Pass |
| F10 | Inventory | Cancel one and reset | Counts become 1/4, then 5/0 | Both states displayed | Pass |
| F11 | Inventory | Repeat reserve and cancel 100 times | Counts remain within 0–5 | Simulated calls preserved the invariant | Pass (simulation) |
| F12 | Contact | Download vCard | Named file with supplied details | Browser download event fired; file contained CRLF lines and expected fields | Pass |
| F13 | Contact | Copy email | Success feedback after copy | Browser displayed success | Pass |
| F14 | Contact | Deny Clipboard API | Fallback succeeds or reports failure | Simulated fallback success and failure both passed | Pass (simulation) |
| A01 | Keyboard | ArrowRight on React.js tab | Node.js selected | Focus and selection moved to Node.js | Pass |
| A02 | Accessibility | Inspect accessible controls | Named controls and selected tab exposed | Browser accessibility tree exposed labels, roles and selected state | Pass |
| A03 | Motion | Inspect reduced-motion rules | Animations and transitions minimized | CSS rule present; no OS preference emulation performed | Code review only |
| R01 | Layout | 320, 375, 390, 430px | No horizontal overflow | Document scroll width equaled client width at each size | Pass |
| R02 | Layout | 768, 1024, 1366, 1440, 1920px | No horizontal overflow | Document scroll width equaled client width at each size | Pass |
| R03 | Layout | Inspect mobile and desktop | Readable layout and controls | Screenshots captured at 390 and 1366px | Pass |
| H01 | Console | Inspect browser errors and warnings | No application errors | Browser log query returned no errors or warnings | Pass |
| H02 | Hosting | Serve under repository subdirectory | Entry page returns HTTP 200 | Local static server returned the page successfully | Pass |
| H03 | Local file | Open file URL in test browser | Page loads directly | Browser policy blocked file navigation | Blocked |
| L01 | External links | Verify remote repositories | URLs resolve to intended destinations | Eventora page accessible; RideX and profile could not be fetched by web tool | Partial |
| L02 | Accessibility | Screen reader, full keyboard traversal and 200% zoom | All content usable | Requires manual review | Pending |
| P01 | Performance | Lighthouse audit | Measure actual scores | No Lighthouse run performed | Not run |

## Issues and fixes

- The original profile used static skill badges. The new tabs expose selection and keyboard navigation.
- The first contact layout wrapped a long LinkedIn label. Shorter visible text and an accessible new-tab note improved the layout.
- The contact feedback region was initially hidden. It now remains present for live announcements.
- The initial vCard name field used the full name as a single component. It now separates family and given names. The downloaded file and simulated content were checked.
- The source link initially looked like plain text. It now has a bordered button treatment and a larger mobile target.

## Limitations and remaining checks

The file URL was blocked by browser policy. Open `index.html` in Chrome locally to confirm direct-file behavior and clipboard permissions. Test with a screen reader, at 200% zoom and with the operating system’s reduced-motion setting. Confirm the RideX and profile destinations, then verify GitHub Pages after publication. LinkedIn access and external navigation were not independently verified. No Lighthouse scores or deployed status are claimed.
