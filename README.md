# Omkar Gadekar — Cybersecurity Portfolio

A responsive, no-build personal portfolio for GitHub Pages. The site uses semantic HTML, one stylesheet, and a small vanilla JavaScript file for mobile navigation, gentle section reveals, and resilient GitHub statistics cards.

## Run locally

Open `index.html` directly, or start a local static server from the repository root:

```powershell
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Deploy to GitHub Pages

The workflow in `.github/workflows/pages.yml` publishes the repository root whenever a commit is pushed to `main`.

1. Open the repository’s **Settings → Pages**.
2. Set the build and deployment source to **GitHub Actions**.
3. Push changes to `main`, or start **Deploy portfolio to GitHub Pages** from the Actions tab.
4. After the workflow succeeds, the project site is available at <https://omx15.github.io/portfolio/>.

The workflow prepares deployment; it does not change repository settings. If a custom domain is configured later, update the canonical URL and Open Graph metadata in `index.html`.

## Content notes

- SentinelForge links to the public [`omx15/Sentinelforge`](https://github.com/omx15/Sentinelforge) repository. Its README describes a synthetic-data SOC dashboard and demo detection API, and documents that it has no live telemetry or production integrations.
- SecureForge links to [`omx15/SecureForge`](https://github.com/omx15/SecureForge) and is labeled as upcoming because the repository is currently empty.
- The hybrid encryption, digital forensics, and web security entries are clearly presented as lab tracks. No matching public repositories were found during preparation, so the page does not invent source links or imply those write-ups are published.
- The certifications and TryHackMe milestone were provided for this portfolio. Their completion status and dates were not independently verified; the page says so explicitly.
- LinkedIn: [linkedin.com/in/omkar-gadekar](https://www.linkedin.com/in/omkar-gadekar/).
- GitHub statistics are loaded lazily from the public `github-readme-stats` image service. If the service is unavailable, the card falls back to a short message and the GitHub profile link remains available.

## Files

```text
.
├── .github/workflows/pages.yml  # GitHub Pages deployment
├── .github/workflows/static.yml # GitHub Pages deployment
├── 404.html                     # Static Pages not-found screen
├── css.css                      # Responsive visual system and layouts
├── favicon.svg                  # Lightweight vector favicon
├── index.html                   # Portfolio content and metadata
├── script.js                    # Navigation and progressive enhancement
└── README.md
```

No API keys, credentials, build tools, or paid dependencies are required.
