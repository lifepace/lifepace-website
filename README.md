# lifepace.eu

The public website: a landing page, the privacy policy, the terms of
service and the imprint.
Plain HTML and one stylesheet, no build step, no cookies, no external
requests.

```text
index.html               landing page
privacy.html             privacy policy (app, web, planned Garmin and Oura connections, website, launch notice)
terms.html               terms of service (draft by the agent, 2026-11-06; to be checked legally before launch)
imprint.html             Impressum (§ 5 DDG)
404.html                 "page not found", served by GitHub Pages for unknown paths
style.css                the app's palette: navy #0E1829, mint #5EE0B8
icon.svg                 the app icon, from lifepace-ios ios/design/AppIcon.svg
favicon.ico              16, 32 and 48 px, rounded
apple-touch-icon.png     180 px, square and opaque (iOS rounds it)
icon-192.png, icon-512.png   rounded, for the web manifest
icon-maskable-512.png    full bleed, for Android's own shapes
og-image.png             1200 x 630 preview for links shared in chats and social media
site.webmanifest         name, colours and icons for "Add to Home Screen"
robots.txt, sitemap.xml  for search engines
CNAME                    lifepace.eu (ignored by the Actions deployment; see below)
```

The PNG icons are cut from the app's own
`Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png`; regenerate them when
the app icon changes. Pages link to `/...` from the site root, so open them
through a local server (`python3 -m http.server`), not as files.

## Before it goes live

- Check that `info@lifepace.eu` (imprint and privacy policy) receives
  mail. The domain's MX points to webgo (`s175.goserver.host`); the
  mailbox or forward must exist there. The MX accepts any recipient at
  `RCPT TO` (an invented address gets `250` too), so only a test mail
  that arrives in the inbox proves it. The home page's "Tell me when it's
  out" button is a `mailto:` link to it; collect those senders in one
  folder, send them the one launch message, then delete them (privacy
  policy section 10, "Launch notice"). Replace the link with a newsletter
  provider's double opt-in form only together with that section.
- Sign webgo's data processing agreement (Auftragsverarbeitungsvertrag) in
  the webgo customer area: privacy policy section 9 names webgo as a
  processor bound by one.
- Imprint and privacy policy name Martin Jöhren and Alexander Schardt as
  private persons. Update both pages once a company is registered (name,
  legal form, register court and number, VAT ID).
- Have the privacy policy reviewed. It describes LifePace as it will work
  at launch: an account, plans made on the server, and the athlete record
  of Tree M (decisions M1-M4 in the engine's
  docs/review-2026-10-02/PLAN.md). Section 9 still has to name the hosting
  provider and the weather service. Section 10
  names GitHub as the only host of this site; update it if the site moves
  elsewhere or if the Cloudflare records below are switched to
  **Proxied** (Cloudflare then sees every request). The review also
  checks:
  - how the two named operators are presented: without a company,
    running LifePace together may make them a GbR or joint controllers
    (Art. 26 GDPR), which can need a different name in section 1 and the
    imprint, or a written arrangement between them.
- Keep section 4's Apple Health table in step with the app's reads
  (lifepace-ios: `ios/Lifepace/Model/Health.swift`, `readTypes`).

## Promises the product must keep

The home page and the privacy policy describe LifePace at launch. Each
promise below is either built in the engine or planned there; the app and
the engine have to deliver it before launch, or the page changes first.

| Promise (page) | Engine state |
| --- | --- |
| Plans from Apple Health or Garmin runs, or runs entered by hand (home) | runs and `usual_easy_run` built; manual entry built in the web app (`internal/app/runlink.go`) |
| First walk-run to marathon (home) | walk-run rungs and goals `general` to `marathon` built |
| "For iPhone, Apple Watch, Garmin and the web" (home) | web app at app.lifepace.eu built, sign-in limited to `allowed_emails` until launch; iPhone app (lifepace-ios) built as a client of it |
| Structured workouts for the next seven days on Apple Watch and Garmin, updated with the plan (home) | Apple Watch: lifepace-ios `Model/WatchSchedule.swift` (WorkoutKit), built. Garmin calendar: `internal/garminconnect/training.go`, built on an evaluation key; needs Garmin production approval |
| Morning check-in, plus sleep, HRV and resting HR against the runner's own range, change today's session (home) | built in the web app (docs/10 §5, `internal/app/readiness.go`); the iPhone app has no check-in yet (`lifepace-2s1s.4`) |
| Preview of the days that change before saving; every plan version kept with its cause (home) | built (`internal/app/preview.go`, `internal/app/history.go`) |
| Moving a session; running paused while ill or injured, then the comeback after a break scaled by its length (home) | built (`R-moved-session*`, `R-illness-hold-running`, `R-running-break`, `R-comeback-*`); the iPhone app does not move sessions yet |
| Strength in the gym, at home or as a 10-minute snack; balance from 65; strength optional (home) | built (`StrengthStyle`, `STRENGTH_SNACK`, `balance.min_age_years`) |
| Every level and every age, first walk-run to marathon (home) | built: walk-run rungs, age in the recovery profile, balance from 65 |
| Optional race estimate, taper with a sharpener, carbohydrate for long runs, heat (home) | built (`R-race-estimate-riegel`, `R-taper-*`, `R-fuelling-long-session`, `R-heat-*`) |
| Fitness age from VO2max (HUNT), habits score out of 100 (home) | built in the web app (`templates/longevity.html`); the iPhone app does not show it yet |
| Run analysis and a score of how closely the run followed the plan (home) | built in the web app (`templates/run.html`, `internal/app/execution.go`) |
| 314 rules, 49 quoting research verbatim, 65 sources, 38 session kinds (home) | counted in `internal/training/config/v1.json` on 2026-12-08, after lifepace-engine#869 (`rules` entries; of them `evidence_status` not `product_default_unvalidated`; distinct `sources[].source_id`; `templates` entries); recount when the config changes |
| Rules traced to a source or marked as our choice; plan says why it changed (home) | evidence labels and plan notes built; no LLM in the planning path |
| Coming later: forgiving streaks and levels; road to a healthy baseline (home) | planned (#330, #327), not tied to launch; the page labels them "Coming later" |
| Own sign-in by e-mail code or passkey, beside Apple and Google; e-mail, passkey public keys and code hashes stored (policy 3) | built in the engine (`internal/auth/email.go`, `internal/auth/passkey.go`); codes sent through webgo SMTP (policy 9) |
| Consent per health topic, fail closed, withdrawal deletes queued data too (policy 5) | Tree M M3, M-d. Policy 5 names six topics since lifepace-engine#869 (daily readiness; injury and pain; body size; heart rate; fitness estimate; feeling unwell); body size, heart rate and fitness estimate follow lifepace-engine docs/11 §5. M3's categories do not yet cover every health input (injuries, waist, feeling ill, period symptoms): map each before launch |
| EU hosting, per-user key for health data, audited access (policy 6) | Tree M M4, M-b, M-c |
| 24-month deletion with a 30-day email, a run's raw file kept with the account (lifepace-engine#637), other raw device data 90 days, plan versions kept (policy 7) | Tree M M4, M-b, M-g |
| Export, withdraw consent and delete the account in the app (policy 11) | Tree M M-b (export, deletion), M-d |
| Garmin: activities; sleep, resting heart rate, HRV status with consent (policy 4) | Tree M M2, M-f; needs Garmin partner approval |
| Runs imported from a zip of FIT files under Settings: the browser sends only the FIT files, other sports discarded, a run kept like a Garmin run (policy 4, 7) | lifepace-engine#501 (`/app/settings/import`); the privacy text ships before the engine change |
| Race weather: only the location rounded to about 11 km leaves (policy 9) | built (docs/10 §9, "Handling the data"); off until launch |
| Usage statistics only after the user switches on "Help improve LifePace", off by default (policy 2, 8) | `/v1/stats` built; the app sends it today without asking (owner decision 2026-10-25: opt-in). The app change is in lifepace-ios, not the engine |
| Body mass trend on Progress: weight per day from entries on the website and from Apple Health, only while the switch is on; kept with the account after it goes off, never used for the plan (policy 4, 5, 7) | built in the engine for lifepace-engine#913 and #918 (`lk.body_masses`, `internal/store/bodymass.go`); the iPhone app's Apple Health send waits on lifepace-ios#125; deleting on switch-off is open in lifepace-engine#926 |
| First run reminder: one e-mail through webgo SMTP the evening before the first run, day and start time stored (policy 3, 9) | built in the engine for lifepace-engine#912 (`lk.first_runs`, `cmd/firstrunreminder.go`) |

## Publish

GitHub Pages serves the site; Cloudflare only answers DNS for lifepace.eu
(registrar: webgo, nameservers: Cloudflare). The records stay **DNS only**
(grey cloud), so visitors talk to GitHub directly and GitHub issues the
HTTPS certificate.

### 1. GitHub

1. The repository must be public, or the `lifepace` organisation on a paid
   plan; GitHub Pages does not serve private repositories on the free plan.
2. Repository Settings → Pages → Source: **GitHub Actions**. The workflow
   `.github/workflows/pages.yml` deploys every tracked file except this
   README and `.github/` on every push to `main`. Run it once by hand
   (Actions → website → Run workflow) if nothing was pushed since.
3. Check <https://lifepace.github.io/> shows the landing page.

### 2. Cloudflare DNS

In the Cloudflare dashboard, lifepace.eu → DNS → Records:

1. Delete the three `A` records left over from webgo (`*`, `lifepace.eu`,
   `www`, all `185.30.32.175`). Do not keep a wildcard record: GitHub warns
   that `*` pointing at Pages lets others claim subdomains.
2. Add, all with Proxy status **DNS only**:

   | Type  | Name  | Content                 |
   |-------|-------|-------------------------|
   | A     | `@`   | `185.199.108.153`       |
   | A     | `@`   | `185.199.109.153`       |
   | A     | `@`   | `185.199.110.153`       |
   | A     | `@`   | `185.199.111.153`       |
   | AAAA  | `@`   | `2606:50c0:8000::153`   |
   | AAAA  | `@`   | `2606:50c0:8001::153`   |
   | AAAA  | `@`   | `2606:50c0:8002::153`   |
   | AAAA  | `@`   | `2606:50c0:8003::153`   |
   | CNAME | `www` | `lifepace.github.io`    |

3. Leave the mail records (`MX`, SPF `TXT`, `dkim._domainkey`, `_dmarc`)
   alone while the mailboxes live at webgo; they deliver mail for
   `info@lifepace.eu`. Replace them only together with the mail provider.

### 3. Custom domain

1. Repository Settings → Pages → Custom domain: `lifepace.eu`, Save. The
   `CNAME` file in this repository is not used by Actions deployments;
   this setting is what counts.
2. Wait for the DNS check to pass and the certificate to be issued (minutes
   to an hour), then tick **Enforce HTTPS**.
3. Recommended: Organisation settings → Pages → Add a verified domain
   `lifepace.eu`, and add the `TXT` record GitHub shows in Cloudflare. This
   stops other GitHub accounts from claiming the domain.

Check: `https://lifepace.eu` and `https://www.lifepace.eu` both show the
landing page with a valid certificate.
