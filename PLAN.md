# Sandra Grudenić — Site Plan

## Phase 1: Static site (current)

Build a nature-themed "about me" page served via GitHub Pages.

**Files:**
- `index.html` — main page (done)
- `style.css` — nature theme (done)
- `README.md` — update with photo, title, lorem ipsum (pending)

**GitHub Pages setup (manual):**
- Repo Settings → Pages → Source: `Deploy from branch` → `main` / `/ (root)`
- Live at: `https://ivo007.github.io/sandra/`

---

## Phase 2: Decap CMS (future)

Let Sandra edit her own page without touching code.

**Files to add:**
- `admin/index.html` — Decap CMS single-page app entry
- `admin/config.yml` — GitHub backend + collection fields

**CMS field mapping** (already wired into current HTML class names):
| CMS field | HTML element |
|---|---|
| `name` | `h1.profile-name` |
| `tagline` | `p.profile-tagline` |
| `body` | `section.about` |
| `image` | `img.profile-photo` |

No HTML restructuring needed when Phase 2 is implemented — class names are stable.

**Auth:** GitHub backend via Netlify identity (OAuth) or self-hosted Git Gateway.
