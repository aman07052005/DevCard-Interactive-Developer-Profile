# DevCard — Interactive Developer Profile

A responsive digital business card for Aman Yadav, Full Stack Developer. Explore project contributions, switch themes and try a small ticket inventory simulation.

![HTML5](https://img.shields.io/badge/HTML5-structure-E34F26) ![CSS3](https://img.shields.io/badge/CSS3-styling-264DE4) ![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E)

## Live demonstration

GitHub Pages is planned. The [proposed address](https://aman07052005.github.io/DevCard-Interactive-Developer-Profile/) has not been deployed or verified.

## Application preview

![DevCard in light mode](assets/light-mode.jpg)

| Dark mode | Mobile view |
| --- | --- |
| ![Dark theme](assets/dark-mode.jpg) | ![Mobile profile](assets/mobile-view.jpg) |

## Project overview

DevCard presents a focused professional profile with an interactive skill explorer, contact actions and a frontend-only inventory demo. The application lives in one HTML file and runs without installation.

## Key features

| Feature | Behavior |
| --- | --- |
| Adaptive theme | Follows the system preference initially and remembers manual choices when storage is available. |
| Skill explorer | Switches between three project contributions and their source links. |
| Ticket simulation | Reserves, cancels and resets a five-ticket inventory. |
| Contact card | Opens GitHub, LinkedIn and email links, copies the email and downloads a vCard. |
| Accessibility | Keyboard-operated tabs, visible focus, status announcements and reduced-motion styling. |

## Interactive skill explorer

![Node.js selected with the RideX contribution](assets/skill-explorer.jpg)

| Skill | Project | Contribution |
| --- | --- | --- |
| React.js | [Eventora](https://github.com/aman07052005/Eventora--Event-Management-Booking-Platform-) | Responsive discovery, filtering, reusable components and dashboards |
| Node.js | [RideX](https://github.com/aman07052005/RideX) | Backend APIs, ride requests and booking lifecycle management |
| MongoDB | [Eventora](https://github.com/aman07052005/Eventora--Event-Management-Booking-Platform-) | Booking data, ticket inventory and reservations |

These are the profile owner’s supplied project contributions. External availability of RideX should be confirmed before publication.

## Interactive ticket demonstration

![Ticket inventory with two reservations](assets/interactive-demo.jpg)

Expand **Try a Mini Demo** to reserve or cancel tickets. Reset restores five available tickets. The simulation keeps state in the page and has no database or backend concurrency guarantees.

## Technology stack

Semantic HTML, CSS custom properties and media queries, inline SVG and vanilla JavaScript. React.js, Node.js and MongoDB describe the explored projects. DevCard itself has no framework, database, build step or runtime network dependencies.

## Design decisions

The identity header uses a restrained indigo palette and geometric artwork. The card is limited to 740px on desktop. Project details stay close to their skill controls, and the demo stays collapsed until requested.

## Light and dark themes

| Light | Dark |
| --- | --- |
| Pale grid background and white card | Deep background and dark card |
| Indigo actions and teal accents | Lighter accents for dark surfaces |

The initial theme is set before rendering. Manual preferences are stored locally when browser storage is available.

## Responsive design

The layout uses a fluid card width, wrapping contact actions and compact skill controls on small screens. The page can scroll vertically when content needs more space.

## Accessibility considerations

The skill explorer supports arrow keys, Home and End. Native buttons, links and disclosure controls retain their keyboard behavior. Focus indicators, text state labels, live feedback and reduced-motion rules support different interaction preferences.

## Project structure

```text
index.html
README.md
TESTING.md
REPORT.md
.gitignore
assets/
  light-mode.jpg
  dark-mode.jpg
  mobile-view.jpg
  skill-explorer.jpg
  interactive-demo.jpg
```

## Local installation and usage

Open `index.html` in a modern browser. No package installation is required. For an HTTP preview, run the following from the project folder if Python is installed.

```powershell
python -m http.server 8000 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:8000/`. Stop the server with Ctrl+C.

## Testing and validation

See [TESTING.md](TESTING.md) for executed checks, limitations and remaining manual checks. Browser checks used a local HTTP server. Direct file navigation was blocked by the test browser’s policy. Lighthouse scores have not been measured.

The [implementation report](REPORT.md) covers the design review and interview discussion points.

## Technical challenges and solutions

The original page had static skills and no inventory or contact features. A single bounded reservation count keeps the inventory consistent. Theme initialization and storage error handling preserve usability when persistence is unavailable. Clipboard failures fall back to the browser’s copy command and report failure if copying is unavailable.

## Future improvements

Verify the published site and external links after deployment. A manual screen-reader and zoom review would complement the keyboard and viewport checks.

## Author

Aman Yadav · Full Stack Developer · India  
[GitHub](https://github.com/aman07052005) · [LinkedIn](https://www.linkedin.com/in/aman-yadav-937b88281/)

## OpenAI Codex

OpenAI Codex assisted with inspecting the original page, implementing the redesign, running checks and preparing this documentation. Screenshots were captured from the running application.

## GitHub publication

The intended repository is [DevCard-Interactive-Developer-Profile](https://github.com/aman07052005/DevCard-Interactive-Developer-Profile). Create an empty repository on GitHub first if it does not exist. Review the public contact information before pushing.

Run these PowerShell commands from the project folder. Inspect each result before continuing.

```powershell
git --version
git status --short --branch
git remote -v
```

If Git reports that this is not a repository, initialize it.

```powershell
git init -b main
```

Stage only the publication files and review the staged changes.

```powershell
git add -- index.html README.md TESTING.md REPORT.md .gitignore assets/light-mode.jpg assets/dark-mode.jpg assets/mobile-view.jpg assets/skill-explorer.jpg assets/interactive-demo.jpg
git diff --cached --stat
git diff --cached
git commit -m "Build interactive DevCard developer profile"
```

If no `origin` remote exists, add it. If one exists, inspect its URL and stop to resolve any mismatch before pushing.

```powershell
git remote -v
git remote add origin https://github.com/aman07052005/DevCard-Interactive-Developer-Profile.git
git branch --show-current
```

For a newly initialized `main` branch, push when ready to publish.

```powershell
git push -u origin main
```

For an existing repository, review its branch and history before choosing a push destination. Do not force push.

### Activate GitHub Pages

1. Open the repository’s **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose **main** and **/(root)**, then save.
4. Wait for deployment, select **Visit site** and verify the page. Update the live link above only after verification.

See [GitHub’s publishing source documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
