# Flash SSO/Login Prototype — Session Memory
_Last updated: 2026-07-30_

## Who
- **Natalia Bonfil** — Product Designer at FlashParking (natalia.bonfil@flashparking.com)
- Figma MCP connector UUID: `33745c8e-7eac-4f37-b0d5-f82527ae3291` (OAuth authenticated)

## The File
`outputs/sso-login-mockup.html` — single-file interactive HTML prototype, ~1,016KB  
Always edit via Python + bash (too large for direct Edit tool).

---

## Screen Map

| ID | Screen | Figma source | Status |
|----|--------|-------------|--------|
| `#s-hub` | Portal Hub | Playground 190:1299 | ✅ Done |
| `#s-login` | Login Entry | Playground 201:3209 | ✅ Done |
| `#s-tnc` | T&C Gate | Playground 203:3427 | ✅ Done |
| `#s-dash` | Dashboard / Confirmation | Playground 164:4683 | ✅ Done |
| `#s-rp` | Recover Password | SSO---Logins 7002:16430 + 16447 | ✅ Done |

### Login sub-states
- `#st-login` — email/password form
- `#st-google` — Google account picker

### Recover Password sub-states
- `#st-rp-a` — Default: "Forgot Password" title, Organization + Work email fields (gap-40 each), "Return to log in" centered
- `#st-rp-error` — Error: pink banner (#fff5f8) "Reset Password failed" (#bf132f) + same two fields
- `#st-rp-sent` — Check icon + "Check your email" + "Back to login" button

### Modals
- `#modal-denied` — Access Denied (Figma 205:3564); "Sign in Again" → login screen
- `#modal-support` — Account Support / Contact Support (Figma 206:3739)

---

## Layout Specs

### Split layout (Login + Recover Password)
- Frame: **1440×1024px**
- Left: highway photo, **720×1024px**, `object-fit: cover`
- Right: `flex:1`, `background:#f5f5f5`, card centered with flexbox
- Footer bar: `position:absolute; bottom:0; height:48px; background:#2e2e2d`; "© 2026 Flash Parking" right-aligned, Overpass Medium 16px white

### Card (Login + Recover Password)
- `width:425px; padding:49px 48px 45px; border-radius:8px`
- `border:1px solid #e0e0e0; box-shadow:0 1px 1.5px rgba(10,12,61,0.12)`
- `display:flex; flex-direction:column; gap:40px; align-items:center`
- FLASH logo: `188×32px` centered
- Content: `flex-col gap-24` → title → form group (`flex-col gap-40`, fields as **siblings** not grouped)
- Each field: `flex-col gap-4` → label → input wrapper (height 48px, border #e0e0e0, radius 4px, padding 0 12px)

---

## Design Tokens

| Purpose | Value |
|---------|-------|
| Interactive blue | `#3257c8` |
| Text primary | `#121212` |
| Text secondary | `#424243` |
| Text tertiary | `#8c8c8c` |
| Inverse surface (footer) | `#2e2e2d` |
| Success subtle | `#dffbe4` |
| Critical subtle | `#fff5f8` |
| Border neutral | `#e0e0e0` |
| Error text | `#bf132f` |
| Error icon fill | `#e04a62` |

**Font:** Overpass — weights 400/500/600/700/800  
- Heading XL: 24px Bold, lh 32px, `#2e2e2d`  
- Body M: 16px Regular, lh 24px  
- Label M: 16px Medium, lh 16px, `#121212`  
- Link: 16px SemiBold, underlined, `#3257c8`

---

## Embedded Assets (permanent base64)
- **Highway JPEG** (~464KB base64): from `uploads/light-trails-2021-08-26-13-39-49-utc.jpg`
- **FLASH logo PNG** (~2.7KB base64): from `uploads/FLASH.png`
- Both embedded in `#s-hub` and `#s-login` inline; all other `[data-hero]` / `[data-logo]` elements are hydrated at runtime by a script at bottom of `<body>`:
  ```js
  document.querySelectorAll('[data-hero]').forEach(img => img.src = heroSrc);
  document.querySelectorAll('[data-logo]').forEach(img => img.src = logoSrc);
  ```

---

## Key JS Functions
```js
goScreen(id, tabBtn)              // ID-based screen nav
setLoginState('login'|'google')   // login sub-state
setRpState('a'|'sent'|'error')    // recover password sub-state
sendRecover()                     // → setRpState('sent')
failRecover()                     // → setRpState('error')
acceptTnC()                       // → goScreen('s-dash') + shows conf-banner + 5s dismiss
openModal(id) / closeModal(id)
flash(msg)                        // bottom toast
```

---

## Figma Files
- **Playground**: key `16X8BSClz5IU4QN6hlU1QZ` — hub, login, T&C, dashboard screens
- **SSO---Logins**: key `5U7J5aV0oqync7ekMrRwem` — banner, recover password, error state

---

## Working Rules
1. Always fetch Figma node before changing any screen — specs change
2. Base64-embed all image assets (Figma URLs expire in 7 days)
3. Edit file via Python script through bash; grep to verify after
4. T&C link opens `https://www.flashparking.com/legal/terms-and-conditions/` in new tab
5. Confirmation banner has **no X/close button** (auto-dismisses 5s) — per Figma 7002:15828
6. Be concise — Natalia prefers no verbose explanations

## Security
A Figma PAT was accidentally shared in a prior session and flagged for revocation. Never use tokens from conversation history.
