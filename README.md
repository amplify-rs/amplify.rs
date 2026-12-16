# amplify.rs

Static website and developer guide for the [Rust Amplify](https://github.com/rust-amplify) crate family (`amplify`, `collections-traits`, `confined`, `confined_io`, `amplify_num`, `amplify_io`, `amplify_derive`, and `amplify_syn`), published at [amplify.rs](https://amplify.rs).

The site is pure HTML5, CSS3, and standalone SVG graphics—no build step, static site generator, JavaScript, CSS animations, cookies, trackers, or external runtime requests.

## Repository Structure

```text
.
├── index.html                  # Overview & highlighted crate capabilities
├── architecture.html           # Dependency DAG, target tiers, features & migration
├── adoption.html               # Crates.io download stats & ecosystem users
├── amplify-num.html            # Bit-sized & custom-sized numerals (amplify_num)
├── confined.html               # Bounded collections & iterators (confined)
├── confined-io.html            # Byte-confined streaming I/O (confined_io)
├── amplify-io.html             # Stream counters, splitting & deque cursors (amplify_io)
├── amplify-syn.html            # Declarative attribute macros (amplify_syn)
├── amplify-derive.html         # Derive macros: Wrapper, Deref, Display, Error, From (amplify_derive)
├── amplify.html                # Shared traits, strategies, errors & macros (amplify)
├── collections.html            # Generic collection traits (collections-traits)
├── style.css                   # Restrained copper & slate typography and responsive layout
├── logo.svg                    # Vector Rust Amplify emblem (favicon, header, hero)
├── favicon.ico                 # Multi-size browser favicon (16x16, 32x32, 48x48)
├── favicon-32x32.png           # 32x32 raster PNG favicon
├── apple-touch-icon.png        # 180x180 iOS/Safari touch icon
├── icon-192.png                # 192x192 web app manifest icon
├── icon-512.png                # 512x512 web app manifest icon
├── site.webmanifest            # Web App Manifest (name, theme color, icons)
├── og/                         # 1200x630 Open Graph & Twitter/X social preview PNGs + GitHub banner
├── logos/                      # Vector emblems of production projects using Amplify
├── diagrams/
│   ├── cap-*.svg               # Technical feature highlight card illustrations
│   ├── crate-architecture.svg  # Facade re-export and inter-crate dependency DAG
│   ├── type-confinement.svg    # Confined<C, MIN, MAX> validation & width-typed lengths
│   └── target-tiers.svg        # Core no_std, alloc, and std capability tiers
├── CNAME                       # Custom domain declaration (amplify.rs) for GitHub Pages
├── .nojekyll                   # Disables Jekyll processing on GitHub Pages
└── .github/workflows/
    └── deploy.yml              # GitHub Actions workflow for GitHub Pages deployment
```

## Running Locally

No compilation, bundler, or package installation is required. All stylesheet and SVG paths are relative, so the site can be previewed either by opening `index.html` directly or by serving the directory over HTTP.

### Option A: Local HTTP Server (Recommended)

Serving over HTTP matches GitHub Pages root routing and MIME types:

Using Python 3 (built into Linux and macOS):

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Or using Rust's [`miniserve`](https://crates.io/crates/miniserve):

```sh
miniserve . --index index.html --host 127.0.0.1 --port 8000
```

Then open <http://127.0.0.1:8000> in any browser.

### Option B: Direct File Open

Open `index.html` directly from the filesystem:

```sh
xdg-open index.html   # Linux
open index.html       # macOS
```

## Hosting on GitHub Pages (`amplify.rs`)

This repository is pre-configured for GitHub Pages with the custom apex domain `amplify.rs`:

- `CNAME` declares `amplify.rs` as the custom domain.
- `.nojekyll` bypasses Jekyll so GitHub Pages serves static HTML, CSS, SVG, and PNG files verbatim.
- `.github/workflows/deploy.yml` stages only the public site assets (`*.html`, `style.css`, `logo.svg`, `favicon.ico`, `favicon-32x32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest`, `og/`, `logos/`, `diagrams/`, `CNAME`, `.nojekyll`) and deploys them to GitHub Pages on pushes to `master` or `main`.
- `og/github-social-preview.png` (`1280×640`) can also be uploaded directly under **Settings → General → Social preview** in the GitHub repository settings.

### DNS Configuration

At the DNS provider for `amplify.rs`, configure the apex (`@`) records pointing to GitHub Pages and an optional `www` redirect record:

| Host / Name | Type | Value |
| --- | --- | --- |
| `@` | `A` | `185.199.108.153` |
| `@` | `A` | `185.199.109.153` |
| `@` | `A` | `185.199.110.153` |
| `@` | `A` | `185.199.111.153` |
| `@` | `AAAA` | `2606:50c0:8000::153` |
| `@` | `AAAA` | `2606:50c0:8001::153` |
| `@` | `AAAA` | `2606:50c0:8002::153` |
| `@` | `AAAA` | `2606:50c0:8003::153` |
| `www` | `CNAME` | `rust-amplify.github.io.` |

### Enabling GitHub Pages in Repository Settings

1. Push this repository to GitHub (for example, `github.com/rust-amplify/amplify.rs` on `master` or `main`).
2. Open **Settings → Pages** in the GitHub repository:
   - **Via GitHub Actions (recommended):** Under **Build and deployment → Source**, select **GitHub Actions**. Trigger `.github/workflows/deploy.yml` by pushing to `master`/`main` or running it manually from the **Actions** tab.
   - **Via Branch Deployment (alternative):** Under **Build and deployment → Source**, select **Deploy from a branch**, choose `master` (or `main`) and `/ (root)`, and save. (If using branch deployment instead of Actions, disable or remove `.github/workflows/deploy.yml`.)
3. Under **Custom domain**, enter `amplify.rs` and click **Save** (branch deployment populates this automatically from `CNAME`).
4. Once GitHub finishes the DNS check and provisions the TLS certificate, check **Enforce HTTPS**.

## Copyright & License

© 2019–2026 [UBIDECO Labs](https://ubideco.org), Institute for Distributed and Cognitive Computing, Switzerland.

Distributed under the MIT and Apache-2.0 licenses, matching the Rust Amplify crate family.
