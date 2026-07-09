# Known Issues

A short list of known, low-impact quirks and the browsers/situations they affect. None of these
affect the generator control, safety, or API — they are cosmetic UI issues on **older browser
engines**. Current desktop browsers and modern iOS/iPadOS are unaffected.

---

## Minor page scroll-jump on very old iOS/iPadOS WebKit

**Affected:** iOS/iPadOS Safari on **old WebKit builds only** (e.g. iPadOS **16.7**). Modern iOS
(iOS 26 and similar), and every desktop browser (Chrome, Firefox, Safari), are **not** affected.

**Symptom:** When you are scrolled all the way to the **bottom** of the page (parked at the footer)
with the **Fuel Projection** and/or **Settings** drawers expanded, the page may nudge upward by a
small amount each time the app polls for fresh status (roughly every few seconds).

**Why:** WebKit has never implemented CSS *scroll anchoring* (the feature every other engine uses to
keep your place when content updates off-screen). GeneratorPi's live UI was reworked in **v1.3.1** so
that a poll touches the page **only when a value actually changed** — which fully resolves the jump on
modern WebKit and all desktop engines. Older WebKit builds carry additional layout quirks that this
approach doesn't completely cover, so a small residual movement can remain there.

**Workarounds:**

* Collapse the **Fuel Projection** / **Settings** drawers when you don't need them — with no drawer
  open, there is nothing above the footer to shift.
* Scroll up a little from the very bottom.
* Where possible, use a current browser / OS version.

---

## Rocker switch appearance on old WebKit

**Affected:** the same old WebKit builds as above (desktop WebKit and older iPadOS), plus older
desktop Safari.

**Symptom / behaviour:** The hero power switch is drawn as a **3-D rocker** using CSS 3-D transforms.
Old WebKit does not render the transformed top cap and bottom lip, which previously left small black
gaps above and below the red face. As of **v1.3.1** those engines fall back to a **flat, trapezoidal
bevel** so the switch still reads as a raised button (no black gaps). Modern Safari, Chrome, and
Firefox render the full 3-D rocker unchanged.

There is nothing to fix here — it's an intentional graceful fallback for engines that can't render the
full effect.

---

*See the [[Troubleshooting|Troubleshooting]] page for operational issues (service not starting,
certificate/TLS, logs), and the [[FAQ|FAQ]] for common questions.*
