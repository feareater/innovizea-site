# innovizea.com — Backlog

**Status** `NOW` · `NEXT` · `LATER` · `BLOCKED` · `DONE` · `CANCELLED` (with a reason).
**Owner** `JEFF` needs console access or a decision · `CLAUDE` code. **Size** `S`/`M`/`L`/`XL`.

> The live public site for Innovizea LLC — consulting, the product hub, the app privacy
> policies, support, and `app-ads.txt`. Static HTML/CSS, no build, served by **GitHub Pages**
> from `main` at the repo root.
>
> ⛔ **Three paths must never move**, because they are registered against live listings:
> `privacy.html` (the privacy policy on all 13 Card Shark listings), `support.html`, and
> `app-ads.txt`. GitHub Pages has no server-side redirects, so moving one silently breaks the
> exact thing it was created to fix. Change the contents freely; never the paths.

---

## EPIC-1 · Adopt the new brand

### SITE-1 · Replace the slab-I favicon with the H·2 mark
**Status** DONE · **Owner** CLAUDE · **Size** S

**Done** in `e101bc6`. Tracked from the brand side as BRAND-1.

The site used to wear `assets/favicon.svg`, the slab "I" — but **innovizea-brand** had settled
on the H·2 mark and the Drydock palette, and this site is one of only two places Innovizea is
currently visible as a brand at all.

That is the whole argument for doing it now: switching cost is near zero today and rises with
every app that adopts either mark. Two marks for one company is the thing the brand study
started over.

Regenerate the raster sizes with `innovizea-brand/render.mjs` rather than by hand — it is
deterministic and covers all five favicon sizes.

- [x] `assets/favicon.svg` → the H·2 mark
- [x] Regenerate `/favicon.ico` and the apple-touch PNG
- [x] Check it at 16px, where the old mark's whole design argument lived — the on-light accents
      in the file are the outcome of that check

### SITE-2 · The race/ update instructions are wrong
**Status** DONE · **Owner** CLAUDE · **Size** S

**Done 2026-08-29.** Tracked from the game's side as RACE-2 in `race/BACKLOG.md`; one change
closes both.

The README said to update `race/index.html` by copying the file in and **re-applying three
deltas by hand**. It was four deltas by then — the download link had been added — so anyone
following it literally would drop one and not notice.

The fix removed the premise rather than correcting the count. The game was folded in from the
private `feareater/RocketScooterRace` (RACE-1): `race/index.html` **is** the game now, there
is no copy to copy from, and `sync-to-site.mjs` is deleted. The deltas survive only as the
`SITE-ONLY BITS` comment inside `index.html`, and they now run the other way — stripped out
for the offline download instead of applied in for the site.

- [x] Rewrite the README section: the file is the game, not a vendored copy
- [x] State that `race-to-the-moon-local.zip` is a committed build artifact, and that editing
      the game does not rebuild it
- [x] Give the two commands — `node build-download.mjs` and `--check`, which reads the
      published zip back and compares it entry-by-entry against a fresh build

The game keeps its own backlog at `race/BACKLOG.md`, which the Backlog Board reads as a
separate project. Race items live there, not here.

---

## EPIC-2 · Listing hygiene

### SITE-3 · Any new app needs its own privacy page
**Status** NOTE · **Owner** BOTH

Standing constraint, and it has already been got wrong once. `privacy.html` says the apps are
for a general adult audience and that no personal data is stored on our servers — **both false
for Thunk**, which is rated E for Everyone and writes a display name to Firebase. It used to
claim it covered "all" Innovizea apps "and future titles"; that scope was narrowed on
2026-08-04.

Do not extend `privacy.html` to cover a new app. Give it its own page, the way
`thunk-privacy.html` exists.

Also: the Card Shark policy text mirrors `CardShark-Suite/INNOVIZEA_PRIVACY_POLICY.md`. Change
one, change the other — that markdown is what the app stores reference.

### SITE-4 · Do not migrate to Cloudflare Pages
**Status** NOTE · **Owner** BOTH

Standing constraint, evaluated and rejected — recorded because it looks like an obvious
improvement and is not. Cloudflare needs the domain on its own nameservers to serve an apex,
and **innovizea.com runs Microsoft 365 mail**. Moving nameservers means migrating
MX/SPF/DKIM/autodiscover and risking business email, to save nothing. GitHub Pages publishes
the apex through four fixed A records and never touches mail.

(This is the same constraint that put **BacklogBoard** on Cloudflare Pages instead — that board
needed auth, which Pages cannot do, and it lives on a subdomain with one CNAME so the zone
never moves.)

### SITE-5 · Two local false alarms will keep recurring when verifying the site
**Status** NOTE · **Owner** BOTH

Standing constraint — both are Jeff's PC, not the site, and both have cost debugging time.

**Norton MITMs TLS**: local `curl` reads `CN=Norton Web/Mail Shield Root` instead of the real
certificate and fails revocation. Use `curl -k` or verify from outside the LAN.

**The Windows DNS client cache** can keep resolving the old GoDaddy IP long after `nslookup`
shows the new one, because `nslookup` queries the resolver directly and bypasses that cache.
The giveaway is a GoDaddy "Page Not Found" on a path while `/` still returns 200. Fix with
`ipconfig /flushdns` plus `chrome://net-internals/#dns` → Clear host cache.

The test that skips DNS entirely:
`curl -k --resolve innovizea.com:443:185.199.108.153 https://innovizea.com/app-ads.txt`

---

## EPIC-3 · Content

### SITE-8 · The Choptick pages claimed a private beta and an Android app
**Status** DONE · **Owner** CLAUDE · **Size** S

**Done 2026-09-03** in `cc498fb`. Two claims on `choptick.html`, and the Choptick cards on
`index.html` and `policies.html`, had gone stale in the direction that costs the most: they
told a reader not to bother.

**"Private beta"** — signup has been open for some time. The product's own deployment answers
this, and is the only thing that should be believed about it:

```
curl -s https://choptick.app/api/auth/config   →  {"signupGated":false}
```

Checkout is configured in production too, so Choptick is live and taking payment. A badge
reading "Private beta" on the one page linking to it is worse than no page.

**"Web & Android"** — the Android and iOS builds are in testing, not something a reader can go
and install. choptick.app says so on its own mobile section, so this site was the only place
claiming otherwise.

- [x] Badges → "Open for signup", "Free plan to start", keeping the two feature badges
- [x] Card kind → "Trading journal · web" on `index.html` and `policies.html`; eyebrow → "web app"
- [x] The mobile position moved into "Where things live", with a `mailto` for access
- [x] Verified against the live site after the Pages build, not just locally

⚠ **No price is repeated on this site, deliberately.** `choptick.html` is a pointer, as the
comment at the top of it says — the product, its pricing, its terms and its privacy policy all
live on choptick.app. Anything stated in two places drifts, and the copy nobody edits is the
one someone reads. The same reasoning is why the privacy policy is linked rather than copied
(SITE-3).

⚠ **This page will go stale again**, because it describes a product that ships from another
repo. When Choptick's mobile apps leave testing, this is the file to change — nothing here
learns it automatically.

### SITE-9 · Screenshots and ad creative on the Choptick page
**Status** DONE · **Owner** CLAUDE · **Size** M

**Done 2026-09-03.** Jeff: *"Since very few people come to that page, I want it
to be a good testing ground."* Five product screenshots and five 1200×628 draft
banners now sit on `choptick.html`, in two labelled sections.

⭐ **Low traffic is the whole point**, and it is a genuinely good idea: creative
can be judged in place, at real size, on a real page, before it goes anywhere
that costs money. The banners are marked *in testing* on the page so a visitor
is not misled about what they are looking at.

- [x] `assets/choptick/shots/` — five WebP captures of the live app
- [x] `assets/choptick/banners/` — five WebP banners, one per message pillar
- [x] `.ck-shots` / `.ck-banners` in `styles.css`; lazy-loaded, real `alt` text
- [x] Verified at 1280px and 420px — no horizontal overflow, nothing broken

⛔ **Every image is shot on Choptick's marketing demo profile, which names no
prop firm and invents every figure.** That is a standing rule of Jeff's, not a
detail of this ticket: no firm is named until there is a partnership. The
generators live in the Choptick repo (`tools/capture-marketing-stills.mjs`,
`tools/marketing-banners.html`) — **do not drop in an image from anywhere else**,
because the Play-store demo profile names four real firms.

⛔ **`.shots` WAS ALREADY TAKEN, AND TAKING IT BROKE games.html.** The first
version of this used `.shots`/`.banners`, which collide with the `.shots`
scroll-snap strip thirteen game sections have used since long before it. Same
specificity, appended later, so the new rules silently won and every game's
screenshot strip became a grid of full-width images. **Nothing errored** — the
game page simply looked wrong, and choptick.html looked fine. Hence `ck-`.
Scope a new component to its product before adding it to a stylesheet that
thirteen pages share.

⚠ **The pricing banner puts $24.99 on this site**, which SITE-8 deliberately kept
off it. That was a decision about page COPY that could silently drift; the price
is now inside an image, where it cannot be grepped and will not be noticed when
it changes. It is here because pricing is the strongest single asset in the ad
kit and the point of the page is to test the kit — but if the price moves, this
image is the thing that will be wrong, and nothing will point at it.

---

## EPIC-4 · Klackity's pages for the hard-levels release
**Goal** innovizea.com's Klackity page and privacy policy describe the game as it now is (hard levels, banner ads, live friends), and Klackity's invite links can open the app

Opened 2026-12-30 from the Games chat (Klackity's DD-75). Klackity's game page (`klackity.html`) and privacy policy (`klackity-privacy.html`) went live on 2026-12-14, before the banner ad, live friends and the hard levels. Klackity's own repo regenerates both (its DD-110 runs `npm run site:bundle`, writing `D:\Documents\Projects\Games\DominoDrop\site-bundle\`); this epic brings them onto the site. Pushing `main` publishes the site (GitHub Pages). Out: any other page, moving any existing path.

### SITE-10 · Update Klackity's game page and privacy policy from its site bundle
**Status** BLOCKED · **Owner** JEFF · **Size** S · **Otto** needs-jeff · **Tokens est** 368k · **Tokens actual** 59k weighted tokens ($0.16)

**Scope** in: `klackity.html`, `klackity-privacy.html`, Klackity's images, the sitemap if a page is added · out: other pages, moving paths, the app itself
**Files** klackity.html, klackity-privacy.html, klackity/, sitemap.xml
**Steps**
1. Check that Klackity's DD-110 is DONE (its backlog: `D:\Documents\Projects\Games\DominoDrop\BACKLOG.md`) and that `D:\Documents\Projects\Games\DominoDrop\site-bundle\` holds the regenerated privacy page and game page; if not, stop without changes and say so.
2. Copy the bundle's privacy page over `klackity-privacy.html` and its game page over `klackity.html`, keeping both paths (they are the URLs Klackity and its store listing use); put any new images under `klackity/` and fix their links.
3. Keep the site's own header, footer and styles as the existing Klackity pages use them; check every link on both pages resolves within the repo or to a live Play or innovizea URL.
**Acceptance**
- Both pages show the new content (the privacy policy names the banner ad and live friends with Delete my data; the game page shows the new screenshots), at the same two paths
**Tests** none (static site)
**Decided** the paths stay `klackity.html` and `klackity-privacy.html`; Klackity's app is changed to point at `klackity-privacy.html` in its DD-110 (Jeff, 2026-12-30)

Runs after DD-110 (Domino Drop)

**2026-12-30** Otto failed at build: the builder made no changes Report: D:\Documents\Projects\Otto\runs\SITE-10-20261230-2137\REPORT.md

**2026-12-30** failed at build: the builder made no changes

**2026-12-30** SITE-10 can't be built until Klackity's DD-110 is done, and DD-110 is itself parked behind DD-101 (both are LATER). What should happen to SITE-10 until then? QUESTION: SITE-10 can't be built until Klackity's DD-110 is done, and DD-110 is itself parked behind DD-101 (both are LATER). What should happen to SITE-10 until then? (options: Park SITE-10 as LATER, and set it back to NEXT · CLAUDE · Otto yes once DD-110 is DONE / Bring DD-101 and DD-110 forward now, then requeue SITE-10 / Drop the DD-110 check and publish the bundle that is in site-bundle now; recommendation: Park SITE-10 as LATER, and set it back to NEXT · CLAUDE · Otto yes once DD-110 is DONE; why: It matches your decision to hold DD-110 for the hard-levels build, stops Otto from failing on the same check again, and avoids publishing a privacy policy that DD-110 hasn't refreshed.)

### SITE-11 · Add Digital Asset Links so Klackity's invite links open the app
**Status** BLOCKED · **Owner** JEFF · **Size** S · **Otto** needs-jeff · **Tokens est** 368k · **Tokens actual** 57k weighted tokens ($0.15)

**Scope** in: `.well-known/assetlinks.json` for `com.innovizea.klackity`, serving it from GitHub Pages · out: other apps' entries unless already known
**Files** .well-known/assetlinks.json (new), .nojekyll
**Steps**
1. Generate the file with `node D:\Documents\Projects\Games\GameKit\tools\applinks.mjs --assetlinks <sha256>` (or write it by hand in Google's format) for package `com.innovizea.klackity`, using the app-signing SHA-256 Jeff gives under **Decided**; if none is given there yet, stop without changes and ask for it (Play Console → Test and release → App integrity → App signing).
2. Make sure GitHub Pages serves `/.well-known/` (the repo already has `.nojekyll`, which lets dot-folders through; confirm).
**Acceptance**
- `/.well-known/assetlinks.json` lists `com.innovizea.klackity` with the app-signing fingerprint, as valid JSON
**Tests** none (static site)
**Decided** app links for Klackity's invites (Jeff, 2026-12-30)

**2026-12-30** Otto needs a decision: What is the app-signing SHA-256 fingerprint for `com.innovizea.klackity`?

**2026-12-30** What is the app-signing SHA-256 fingerprint for `com.innovizea.klackity`? QUESTION: What is the app-signing SHA-256 fingerprint for `com.innovizea.klackity`? (options: Add it under SITE-11's **Decided** and requeue / Drop SITE-11; recommendation: Add it under SITE-11's **Decided** and requeue; why: `assetlinks.json` can't verify app links without the real Play app-signing fingerprint.)

**2026-12-30** Decision (auto): options Add it under SITE-11's **Decided** and requeue / Drop SITE-11, chose Add it under SITE-11's **Decided** and requeue, because `assetlinks.json` can't verify app links without the real Play app-signing fingerprint.
