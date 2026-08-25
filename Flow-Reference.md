# Flow Reference

## `[screenwright]` section

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `output_dir` | string | `"docs/screenshots"` | Where to write PNGs and markdown |
| `base_url` | string | `""` | Base URL prepended to relative paths in `navigate` steps |
| `vision_describe` | bool | `true` | Whether to call the vision model at all |

## `[vision]` section

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `provider` | string | `"anthropic"` | `"anthropic"`, `"openai"`, or `"ollama"` |
| `model` | string | `"claude-haiku-4-5"` | For OpenAI: `"gpt-4o-mini"`. For Ollama: `"moondream"`, `"llava"`, `"qwen2-vl"` |
| `structured_metadata` | bool | `true` | Return JSON metadata alongside plain description |
| `prompt` | string | *(built-in)* | Override the describe prompt sent to the vision model |

See **[Vision Providers](Vision-Providers)** for setup per provider.

## Flow-level fields

Set on `[[flows]]`, not on individual steps:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `name` | string | required | Flow name — becomes the output subdirectory |
| `viewport_width` / `viewport_height` | int | `1280` / `720` | Browser viewport size for every step in this flow |
| `timeout_ms` | int | `30000` | Default timeout for navigation and actions — a step that exceeds it fails with a clear "Timeout" error via the normal per-step error handling, rather than hanging |
| `record` | bool | `false` | Record the whole flow as `.webm` video |
| `record_width` / `record_height` | int | `1280` / `720` | Video dimensions |
| `record_mp4` | bool | `false` | Also transcode to `.mp4` via `ffmpeg` |
| `storage_state` | string | `null` | Path to a Playwright `storage_state` JSON file (cookies + localStorage) — load an already-authenticated session instead of scripting a login. See [Credentials in login flows](#credentials-in-login-flows) below. |
| `har` | bool | `false` | Record the flow's network traffic to `{flow_name}.har`. See [Network Capture](#network-capture) below. |

See **[Video Recording](Video-Recording)**.

## Step types

| Action | Required fields | Optional fields | Notes |
|--------|----------------|-----------------|-------|
| `navigate` | `url` | `wait_until` (`load` default; `domcontentloaded`/`networkidle`/`commit`) | Relative URLs (starting `/`) are joined to `base_url`. Use `domcontentloaded` for apps with a persistent websocket/SSE connection (live dashboards, log viewers) — `networkidle` times out on them since the connection never idles. |
| `capture` | `name` | `selector`, `accessibility_snapshot` (bool), `pdf` (bool), `variants` (list), `animations` (`"disabled"`/`"allow"`), `mask` (list of selectors), `mask_color` (string) | Screenshot the full page, or a CSS-selected element. `accessibility_snapshot`/`pdf` write `{name}.aria.yaml`/`{name}.pdf` (whole-page, not scoped to `selector`). `variants` captures once per viewport/color-scheme combination. `animations`/`mask`/`mask_color` control determinism. See [Accessibility Snapshots](#accessibility-snapshots), [PDF Export](#pdf-export), [Capture Variants](#capture-variants), and [Deterministic Captures](#deterministic-captures) below. |
| `fill` | `selector`, `value` | `secret` (bool, default `false`) | Fill an input field. `value` may be `${ENV_VAR}` to pull from the environment instead of a literal — required (not optional) when `secret = true`. See [Credentials in Login Flows](#credentials-in-login-flows) below. |
| `click` | `selector` | — | Click an element |
| `wait` | `ms` | — | Wait N milliseconds (max 300000 / 5 minutes — a raw sleep, not a ceiling like `timeout_ms`, so it's bounded to catch a seconds-vs-milliseconds typo rather than hanging the flow for hours) |
| `hover` | `selector` | — | Triggers `:hover` CSS / `mouseenter`/`mouseover` — capture right after to catch hover states, tooltips, CSS-driven dropdown menus |
| `press` | `selector`, `key` | — | Press a keyboard key |
| `check` | `selector` | `checked` (bool, default `true`) | Check or uncheck a checkbox/radio input |
| `select` | `selector`, `value` | — | Choose an option in a native `<select>` by its `value` attribute |

## Credentials in login flows

Don't put a literal password/token in the TOML. Use `${ENV_VAR}` interpolation, and mark the
step `secret = true` so Screenwright refuses to load the config if the value isn't an env-var
reference:

```toml
[[flows.steps]]
action = "fill"
selector = "#password"
value = "${DB_PASSWORD}"
secret = true
```

`${ENV_VAR}` interpolation also works on non-secret `fill` steps for any dynamic value. Note this
only controls what's typed into the page — it does not redact a subsequent `capture` step's
screenshot of that field.

### Skipping login entirely with `storage_state`

For internal apps where re-running a login every capture is slow or fragile (2FA, CAPTCHAs, rate
limits), load an already-authenticated session instead of scripting the login:

```toml
[[flows]]
name = "admin-dashboard"
storage_state = "auth/admin-session.json"

  [[flows.steps]]
  action = "navigate"
  url = "/admin"   # already logged in
```

Generate the file once, outside Screenwright: `playwright codegen
--save-storage=auth/admin-session.json https://your-app.example.com`, log in manually, close the
window. Treat that file as a credential — a live, replayable session, not just a password. Keep
it out of version control and rotate it if the session expires or is revoked.

## Network capture

Set `har = true` on a flow to record its network traffic to `{flow_name}.har`:

```toml
[[flows]]
name = "checkout"
har  = true
```

Useful for debugging why a capture rendered blank or wrong — a failed API call, a slow resource,
a redirect loop — without reproducing interactively; open the `.har` in Chrome DevTools' Network
tab or any HAR viewer. Flow-scoped like `record`, for the same reason: it only flushes on
page/context close, so it can't toggle mid-flow. Composes fine with `record = true`.

## Capturing interactive UI states

`hover`, `check`, and `select` exist to capture non-default UI states for docs — a hovered
button/tooltip, a checked checkbox, a selected dropdown option — by driving the real DOM state
and following with a `capture` step:

```toml
[[flows.steps]]
action = "hover"
selector = "#nav-menu-trigger"

[[flows.steps]]
action = "capture"
name = "menu-hover-state"
```

**Hard limitation (universal, not Screenwright-specific):** an open native OS `<select>`
dropdown popup can't be screenshotted by any automation tool — Playwright, Puppeteer, Selenium,
or a live browser-extension controller — because the OS compositor draws it, not the page DOM.
`select` sets the resulting value/state, not the open-popup moment. Custom DOM-based comboboxes
(React-select, MUI Select, Radix, Headless UI) don't have this problem — `click` + `capture`
works fine on those.

## Accessibility snapshots

Set `accessibility_snapshot = true` on a `capture` step to also write the page's accessibility
tree (Playwright's `aria_snapshot()`) alongside the PNG:

```toml
[[flows.steps]]
action = "capture"
name   = "dashboard"
accessibility_snapshot = true
```

Produces `{flow_name}/dashboard.aria.yaml`:

```yaml
- heading "Dashboard" [level=1]
- button "New project"
```

Always whole-page, not scoped to a `selector` on the same step — `aria_snapshot()` is a
page/locator method Playwright doesn't expose on the element handle this step's selector-scoped
screenshot path uses. Free and exact (what assistive technology actually sees), versus a vision
model's paid, approximate description of the same PNG — often more useful input for an *agent*
consuming Screenwright's output than the screenshot itself.

## PDF export

Set `pdf = true` on a `capture` step to also save the page as a PDF (`{flow_name}/{name}.pdf`)
alongside the PNG:

```toml
[[flows.steps]]
action = "capture"
name   = "invoice"
pdf    = true
```

Like `accessibility_snapshot`, always whole-page — `page.pdf()` is a page-level, Chromium-only
API, not scoped to `selector`. Useful for print-formatted output or archiving a page's full
content beyond what fits in a viewport screenshot.

## Capture variants

Set `variants` on a `capture` step to capture it once per variant — mobile + desktop, light +
dark — instead of duplicating the whole flow per combination:

```toml
[[flows.steps]]
action = "capture"
name   = "dashboard"

  [[flows.steps.variants]]
  name = "mobile"
  viewport_width  = 390
  viewport_height = 844

  [[flows.steps.variants]]
  name = "desktop-dark"
  viewport_width  = 1280
  viewport_height = 720
  color_scheme    = "dark"
```

Produces `dashboard-mobile.png` and `dashboard-desktop-dark.png` — `variants` replaces the
single capture entirely, no unsuffixed `dashboard.png`. Each variant field is optional and falls
back to the flow's own default; this fallback applies fresh to each variant, not just once at
the end of the step, so a `dark` variant followed by one that doesn't set `color_scheme` renders
`"light"`, not a leftover `"dark"`. `accessibility_snapshot`/`pdf` on the same step apply per
variant too. Viewport/color-scheme changes are restored to the flow's defaults immediately after
the last variant, so later steps aren't left running under a variant's settings.

Interaction with `record = true`: video frame size is fixed at context creation and can't change
mid-recording (same constraint as [Video Recording](Video-Recording)) — a variant's viewport
still applies to what's rendered, it just doesn't resize the video itself.

## Deterministic captures

Two `capture` step options cut screenshot noise that has nothing to do with what you're actually
documenting:

```toml
[[flows.steps]]
action = "capture"
name   = "dashboard"
mask   = ["#live-clock", ".user-avatar"]
```

**`animations`** (default `"disabled"`) freezes CSS animations/transitions for the screenshot —
Screenwright defaults this to `"disabled"`, a deliberate departure from Playwright's own default
of `"allow"`, since a random mid-animation frame is rarely what you want captured and is the
single biggest source of unnecessary diffs between otherwise-identical runs. Set `"allow"` when
the animation itself is what's being documented.

**`mask`** (default `[]`) fills matched elements with a solid color (`mask_color`, default
Playwright's own bright pink) before capturing — for real content that isn't the point: a live
clock, a per-session avatar, an email address. Unlike `selector`, a `mask` selector matching
nothing is a silent no-op, not a flow failure.

## Output format

```
docs/screenshots/
  {flow_name}/
    {capture_name}.png
    {capture_name}.json     # structured metadata, when structured_metadata = true
    {flow_name}.webm        # when record = true
    {flow_name}.mp4         # when record_mp4 = true
    index.md
  README.md                 # index of all flows
```

`{capture_name}.json` shape:

```json
{
  "description": "Login form with email and password fields",
  "components": ["form", "input", "button"],
  "state": "empty",
  "title": "Sign In",
  "errors_visible": false,
  "accessibility_notes": "Password field lacks a visible label"
}
```
