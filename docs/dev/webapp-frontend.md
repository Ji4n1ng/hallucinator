# Webapp frontend rules

The browser UI of `hallucinator-webapp` is in [`hallucinator-rs/crates/hallucinator-webapp/static/`](../../hallucinator-rs/crates/hallucinator-webapp/static/). It has no build step. Paths below are relative to that crate.

## Design and accessibility

- The UI follows the web-design rules of Modern Web Guidance (since HALLU-005). Check new UI against them.
- Colours are tokens in `static/app.css` `:root`, with a dark block under `prefers-color-scheme: dark`. Add a token for each new colour, in both blocks.
- Contrast: text needs 4.5:1. Control borders and focus rings need 3:1 (`--control-border`, `--focus`).
- [`DESIGN.md`](../../DESIGN.md) (repo root) holds the AA tokens and the dark scheme. Keep it the same as `app.css`.
- Font sizes in rem. Do not set a fixed `height` on an element with text. Targets are at least 24 px.
- Do not put needed text only in a `title` attribute: keyboard and touch users cannot open it. Show the text, as for the database path source, the agent note and the token expiry. A `title` that repeats shown text, or the exact time on a `<time>`, can stay.

## Helpers in `static/app.js`

- Modals: use `openModal()` / `confirmDialog()`. They are native `<dialog>`s (`showModal()`, `closedby="any"` with a Safari fallback). The narrow-screen reference drawer is a `<dialog>` too.
- `#toasts` moves into the top open dialog, so `toast()` stays visible above a modal.
- Forms: `h("label", …)` that wraps a control gets `for=` automatically. Use `field(label, control, hint)` for a hint.
- Form errors: `setFieldError(errEl, msg, control)` and `clearFieldErrors()`. They set `aria-invalid` and `aria-describedby`, and move focus.
- `dropdown(…, { panel: true })` is a disclosure that holds a form. Without `panel` it is a menu with arrow keys.
- The router owns `location.hash`. Never use `href="#id"` for an in-page jump. Move focus in script (see the skip link).

## Static files and fonts

- The CSP allows fonts, scripts and styles only from our own origin (`'self'`).
- DM Sans is in `static/`: variable woff2, latin and latin-ext, licence in `dm-sans-OFL.txt`. Do not add Google Fonts or a CDN: they are blocked in mainland China.
- Each static file must be in `ASSETS` in `src/api/mod.rs`. That list embeds the file and serves `/static/<name>`. A file that is not in the list gives 404, also with `--static-dir`.
