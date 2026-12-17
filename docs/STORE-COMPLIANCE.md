# Store compliance

The answers to give App Store Connect and Google Play Console, worked out once
so they are not improvised at midnight on the deadline.

Every answer here is an attestation. A wrong one is not a typo — it is a false
statement to the platform, and both stores treat it as grounds for removal.

Companion to `PRIVACY.md`. Where a question maps onto something the code does,
the file is named so it can be checked rather than believed.

---

## 1. Apple — App Privacy ("nutrition label")

| Question | Answer | Why |
|---|---|---|
| Contact Info → Email Address | **Collected. Linked to identity. App Functionality.** Not used for tracking | Account sign-up |
| User Content → Other | **Collected. Linked to identity. App Functionality** | Case progress is user-generated in the loosest sense; declaring it is safer than arguing it is not |
| Purchases | **Collected. Linked to identity. App Functionality** | RevenueCat entitlements |
| Identifiers → User ID | **Collected. Linked to identity. App Functionality** | The Supabase UUID sent to RevenueCat |
| Identifiers → Device ID | **Not collected** | Nothing in the build reads one |
| Usage Data, Diagnostics, Location, Contacts, Health, Financial | **Not collected** | No analytics, no crash SDK, no permission for any of it |
| Tracking | **No.** No ATT prompt needed | Nothing is shared with a data broker or used for cross-app advertising |

If a player never signs in, none of the above is collected at all. Apple's form
has no way to say that, which is why the label looks heavier than the app is.

## 2. Google Play — Data safety

Same content, their vocabulary:

- **Collected:** email address; app activity (case progress); purchase history;
  user IDs.
- **Shared:** none. Sending data to your own processor is not "sharing" under
  Google's definition.
- **Encrypted in transit:** yes, TLS throughout.
- **Users can request deletion:** yes — **in-app and by a web route**. Both are
  required.
  - In-app: Settings → Account → Delete account
  - Web: the "Delete my account" email route in `PRIVACY.md` section 5
- **Committed to the Play Families policy:** no. This app is not aimed at
  children.

## 3. Account deletion — the URL Google asks for

Google requires a link reachable **without installing the app**. The privacy
policy's deletion section, on the GitHub Pages site:

```
https://armaanawesome.github.io/read-receipts/privacy/#deleting-your-account-if-you-have-already-uninstalled
```

**This 404s until Pages is enabled** — Settings > Pages > Deploy from a branch >
master > / (root). Do that before entering the URL in Play Console, or the
review will fail on a dead link. The `_config.yml` and the front matter in
`PRIVACY.md` are already in place; only the setting is missing.

## 4. Age rating

Be honest here. The content is murder throughout, grief in several packs, a
crisis line in two, and a suicide-adjacent thread in `the-understudy`.

**Apple:** expect **12+ or 17+** depending on the answers. Declare
*Infrequent/Mild Realistic Violence* and *Infrequent/Mild Mature or Suggestive
Themes* at minimum. If the questionnaire asks about suicide or self-harm
references, say yes — `the-understudy` has one.

**Google / IARC:** the questionnaire is generated per territory. Declare
violence references and the suicide theme. Expect PEGI 12–16, ESRB Teen.

Under-rating is the single most common reason a narrative game is pulled after
launch, and re-rating an app that has already been downloaded is worse than
rating it correctly on day one.

## 5. Encryption declaration

`app.json` sets `ITSAppUsesNonExemptEncryption: false`.

Correct: the app uses HTTPS/TLS and the platform's own crypto and nothing else.
No proprietary or non-standard encryption is implemented. That is the exemption
this flag declares, and it means no annual self-classification report and no
French import declaration.

Revisit only if the app ever ships its own crypto — which it should not.

## 6. EU Digital Services Act — trader status

Apple has required trader verification since February 2025 and **publishes the
trader's name and address on the public store listing** for anyone distributing
in the EU.

**This is a decision, not a checkbox.** For a solo developer it means a home
address becomes public unless a service address is arranged first. See
`docs/LEGAL-REVIEW.md`, Count 11. Nothing ships in the EU until it is resolved.

## 7. European Accessibility Act

Directive (EU) 2019/882 has applied since 28 June 2025 and covers e-commerce
services, which an app selling digital content to EU consumers is.

**The microenterprise exemption for services applies** — fewer than 10 staff and
turnover at or below EUR 2m. Read Receipts is one person.

Recorded rather than assumed, and worth noting the app would be in decent shape
regardless: WCAG-checked contrast tokens with a documented non-text-only colour,
`accessibilityRole="adjustable"` on the volume control, a reduce-motion setting,
and hit targets held to a minimum size in `theme.hit`. If the exemption is ever
questioned, that is the evidence.

## 8. Apple guidelines this app has specifically been checked against

| Guideline | Status |
|---|---|
| 2.5.4 — background modes without functionality | **Fixed.** `UIBackgroundModes` removed; OneSignal was cut and nothing used it |
| 3.1.1 — in-app purchase for digital content | Compliant. All purchases via StoreKit through RevenueCat |
| 3.1.2 — subscriptions | n/a. One-time purchase, and the paywall says so |
| 5.1.1(i) — privacy policy | **Fixed.** `PRIVACY.md`, linked in-app |
| 5.1.1(v) — account deletion | **Fixed.** Settings → Account → Delete account |
| 5.1.2 — data minimisation | Compliant. Email and progress, nothing else |
| 1.1.1 — objectionable content | Fiction, rated honestly, with a support-resources note in Settings |
| 2.3.3 — screenshots must show the real app | **Not yet done.** Screenshots are outstanding. Do not stage anything the app does not do |

## 8a. Third-party sign-in

**Status (2026-12-17): hidden.** `PROVIDER_SIGN_IN_ENABLED` in
`src/ui/AuthProviderButtons.tsx` is `false`, so version 1 ships email sign-in
only, which both stores accept. Neither requirement below applies while it is
off. Turn it on only after both providers are live in Supabase *and* the
official artwork is in.

The app can offer Continue with Google and Continue with Apple
(`src/ui/AuthProviderButtons.tsx`). Two store requirements follow from that, and
neither is satisfied yet.

**Apple, Guideline 4.8 -- Sign in with Apple.** Required wherever a third-party
sign-in is offered. The app offers it, so this is met in principle. It is only
genuinely met once Apple is enabled in the Supabase dashboard, which needs a
paid Apple Developer account.

**Brand assets -- NOT done, deliberately.** Google requires their "G" mark on a
white or blue field with approved wording; Apple requires their mark and one of
their approved strings. This project ships no SVG library and no brand assets,
so the buttons use the app's own type and colours instead. That is the right
call for now -- a hand-drawn approximation is a trademark problem *and* looks
wrong beside the real thing -- but it is not submittable.

Before submission: fetch the official assets from Google Identity's branding
guidelines and Apple's Sign in with Apple resources, and replace the labels.
The component is deliberately one file with a `PROVIDERS` array so this is a
contained change.

**Apple's order rule.** Sign in with Apple must be presented no less
prominently than other options. `PROVIDERS` is ordered Apple first for exactly
this reason; keep it that way.

## 9. Before submitting

- [ ] Contact email and postal address filled into `PRIVACY.md` and `TERMS.md`
- [ ] Supabase region recorded in `docs/DATA-PROCESSING.md`
- [ ] Both DPAs accepted and dated
- [ ] `delete-account` Edge Function deployed and tested against a throwaway account
- [ ] Age rating questionnaire answered honestly, both stores
- [ ] Privacy policy URL entered in both consoles
- [ ] Account deletion URL entered in Play Console
- [ ] DSA trader address decided (EU only)
- [ ] Screenshots taken from the real app -- iPhone 6.9" (1320 x 2868, no
      Android status bar in shot) and Play (long side at most 2x the short side)
- [ ] Play listing art: 512 x 512 icon and 1024 x 500 feature graphic
- [ ] Custom SMTP set in Supabase -- the built-in sender only reaches the
      project's own team, so password-reset codes never reach players
- [ ] RevenueCat `appl_` / `goog_` keys registered as `EXPO_PUBLIC_RC_IOS_KEY` /
      `EXPO_PUBLIC_RC_ANDROID_KEY` in the EAS `production` environment
- [x] Supabase URL and anon key in the EAS `production` environment (shared
      with `preview`, 2026-12-18; the unused OneSignal variable was deleted)
- [x] Google / Apple sign-in hidden for v1 (section 8a)
- [x] iPad support off (`supportsTablet: false`), so no iPad screenshots
- [x] Android adaptive icon (`assets/adaptive-icon.png`)
