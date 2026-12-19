<h1 align="center">DevCard</h1>

<p align="center">
  <strong>Aman Yadav · Full Stack Developer</strong><br>
  Explore the projects behind my skills, then try reserving the last ticket at an event.
</p>

<h3 align="center">
  <a href="https://aman07052005.github.io/DevCard-Interactive-Developer-Profile/">Launch live demo ↗</a>
  &nbsp; · &nbsp;
  <a href="https://aman07052005.github.io/DevCard-Interactive-Developer-Profile/#tickets">Try the ticket simulator</a>
  &nbsp; · &nbsp;
  <a href="TESTING.md">Test results</a>
</h3>

<p align="center">
  <a href="https://aman07052005.github.io/DevCard-Interactive-Developer-Profile/"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/dark-mode.jpg">
    <img src="assets/light-mode.jpg" width="72%" alt="Open DevCard on GitHub Pages. The desktop view shows Aman’s profile, project tabs and contact options.">
  </picture></a>
  <a href="https://aman07052005.github.io/DevCard-Interactive-Developer-Profile/#skills-heading"><img src="assets/mobile-view.jpg" width="24%" alt="Open the skill explorer. The phone layout shows the React.js contribution to Eventora."></a>
</p>

<p align="center"><sub>HTML · CSS · Vanilla JavaScript · Inline SVG · GitHub Pages</sub></p>

## Try it in 30 seconds

1. **[Explore a project](https://aman07052005.github.io/DevCard-Interactive-Developer-Profile/#skills-heading).** Select **Node.js** to switch from Eventora to RideX. The description and source link change together. Use <kbd>←</kbd> and <kbd>→</kbd> to move between skills.
2. **[Sell out the event](https://aman07052005.github.io/DevCard-Interactive-Developer-Profile/#tickets).** Expand **Try a Mini Demo** if needed. Click **Reserve one** five times. When the last ticket goes, the card disables the button. **Cancel one** reopens a spot.
3. **Switch themes and reload.** The card remembers your theme when browser storage is available. All five tickets become available again.

## How the ticket demo works

The simulator models a small part of [Eventora](https://github.com/aman07052005/Eventora--Event-Management-Booking-Platform-). It runs entirely in the browser and creates no real bookings.

[![Two tickets reserved and three available. Open the simulator to try it.](assets/interactive-demo.jpg)](https://aman07052005.github.io/DevCard-Interactive-Developer-Profile/#tickets)

**One number drives the interface.** The [inventory logic](https://github.com/aman07052005/DevCard-Interactive-Developer-Profile/blob/main/index.html#L446-L477) stores only the reservation count. It calculates `available = 5 - reserved` on every change, so the totals, ticket labels and button states stay in sync.

| Action | Available | Reserved | What changes |
| --- | ---: | ---: | --- |
| Start or reset | 5 | 0 | Cancel is disabled |
| Reserve twice | 3 | 2 | Both actions are available |
| Reserve the last three | 0 | 5 | Reserve is disabled and the card announces “Sold out” |
| Cancel one | 1 | 4 | Reserve is available again |

## Projects behind the skills

| Skill | Project source | My contribution |
| --- | --- | --- |
| React.js | [Eventora](https://github.com/aman07052005/Eventora--Event-Management-Booking-Platform-) | Built event discovery, interactive filters and reusable dashboard components. |
| Node.js | [RideX](https://github.com/aman07052005/RideX) | Implemented APIs for ride requests and booking status changes. |
| MongoDB | [Eventora](https://github.com/aman07052005/Eventora--Event-Management-Booking-Platform-) | Managed booking records, ticket inventory and reservations. |

<details>
<summary><strong>See the Node.js tab and RideX source link</strong></summary>

[![Node.js selected in the skill explorer with the RideX contribution and source link visible](assets/skill-explorer.jpg)](https://aman07052005.github.io/DevCard-Interactive-Developer-Profile/#skills-heading)

</details>

## Details worth trying

- **Keyboard navigation.** With a skill tab focused, press <kbd>Home</kbd> or <kbd>End</kbd> to jump to the first or last skill. Visible focus indicators show where you are.
- **Theme preferences.** The card follows your system settings until you make a choice. The theme switch still works if the browser blocks storage.
- **Contact export.** Choose **Download contact** to generate a vCard locally, or **Copy email** for a quick introduction. A status message reports whether copying succeeded.
- **Accessible feedback.** Ticket labels show availability in text as well as color. Live regions announce updates, and the interface respects reduced-motion preferences.

## Verification

Local browser checks found no horizontal overflow at **nine viewport widths from 320 to 1920 px**. On GitHub Pages, checks covered theme persistence, skill switching, sellout, cancellation and reset.

[Read the test cases and limitations](TESTING.md) · [Inspect the application source](index.html)

<details>
<summary><strong>Run locally</strong></summary>

All application code lives in `index.html`. Open it directly in a browser, or run this command from the repository root with Python 3 to test over HTTP.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Visit [localhost](http://127.0.0.1:8000/) and stop the server with <kbd>Ctrl</kbd> + <kbd>C</kbd>. No packages, build step or API keys are required.

</details>

---

Built by [Aman Yadav](https://github.com/aman07052005) · [LinkedIn](https://www.linkedin.com/in/aman-yadav-937b88281/)

OpenAI Codex assisted with implementation, testing and documentation.
