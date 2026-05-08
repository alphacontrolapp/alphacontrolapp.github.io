# Alpha Control — public pages

Static HTML for the privacy / terms / support pages linked from inside the iOS app + filed as the Privacy Policy URL in App Store Connect. Hosted via GitHub Pages.

## What's here

```
docs/
├── README.md         this file
├── index.html        landing page at the root URL
├── privacy/
│   └── index.html    served at /privacy
├── terms/
│   └── index.html    served at /terms
└── support/
    └── index.html    served at /support
```

URL pattern when deployed: `https://<org>.github.io/{,privacy,terms,support}` — folder-style, no `.html` suffix.

## Deployment (one-time)

The first release goes through these steps. After that you only push to `main` and GitHub Pages rebuilds automatically.

### 1. (Done) Brand-only GitHub organisation

Org: **`alphacontrolapp`** (URL prefix `alphacontrolapp.github.io`).
Contact: **`alphacontrolapps@proton.me`** (note: org name singular, mailbox plural — functional but worth aligning to `alphacontrolapp@proton.me` if you can grab the singular alias).

### 3. Create the special repo `<orgname>.github.io`

Inside the new org, create a public repo named exactly `<orgname>.github.io`. GitHub Pages auto-detects this name and serves the repo's root branch as the org's user page.

### 4. Configure git author for this repo (privacy)

Before the first commit, set a brand-only commit identity so the public commit history doesn't leak your personal email:

```bash
cd path/to/the/new-repo
git config user.email "alphacontrolapps@proton.me"
git config user.name "Alpha Control"
```

(These overrides apply to this repo only — your global git config is untouched.)

### 5. Copy the contents of this `docs/` folder to the new repo's root

Either:

```bash
# inside this SelanaControl repo
cp -r docs/* /path/to/<orgname>.github.io/
cd /path/to/<orgname>.github.io
git add . && git commit -m "Initial public pages" && git push -u origin main
```

Or do it via GitHub's web UI (drag-drop the files).

### 6. Enable GitHub Pages

In the new repo: Settings → Pages → Source = `Deploy from a branch`, Branch = `main` / `(root)`. Click Save. Within ~1 minute the URLs are live:

- `https://<orgname>.github.io/`
- `https://<orgname>.github.io/privacy`
- `https://<orgname>.github.io/terms`
- `https://<orgname>.github.io/support`

### 7. (Done) Contact placeholder replaced

All 3 `index.html` files now reference `alphacontrolapps@proton.me`. If you switch the mailbox later, do:

```bash
grep -rl "alphacontrolapps@proton.me" docs/ | xargs sed -i '' 's/alphacontrolapps@proton.me/your.new.address@example.com/g'
```

### 8. Update the iOS app's URLs to match

The 3 in-app links live in `Sources/Views/SystemInfoView.swift`. Find:

```swift
aboutLink(title: "Privacy policy", url: "https://alphacontrolapp.github.io/privacy")
aboutLink(title: "Terms of use",  url: "https://alphacontrolapp.github.io/terms")
aboutLink(title: "Support",       url: "https://alphacontrolapp.github.io/support")
```

If you picked a different org name, find-replace `alphactrl` with your actual org. Rebuild + redeploy via `./build.sh`.

### 9. Set the App Store Connect Privacy Policy URL

App Store Connect → My Apps → Alpha Control → App Information → General Information → **Privacy Policy URL**:

```
https://<orgname>.github.io/privacy
```

This field is required for submission and must point to a working page that matches the App Privacy nutrition labels.

## Updating later

After the initial deploy, just edit + push. Pages rebuild automatically. The change date at the top of each policy page should move forward when material practices change.

## Verify before submission

```bash
curl -sI https://<orgname>.github.io/privacy   | head -1
curl -sI https://<orgname>.github.io/terms     | head -1
curl -sI https://<orgname>.github.io/support   | head -1
# All three should print: HTTP/2 200
```

Open each in Safari to confirm rendering, contact email is real (not the placeholder), and content matches App Privacy nutrition labels in `APP_STORE_SUBMISSION.md` §5.
