# Animas onboarding 2.0: dev handoff

**Live preview:** https://ryanajt.github.io/animas-onboarding-preview/
**Test link (no real email, wallet or balance):** https://ryanajt.github.io/animas-onboarding-preview/?test=1
**Repo:** https://github.com/RyanAJT/animas-onboarding-preview
**Your current flow, redesigned (start here):** https://ryanajt.github.io/animas-onboarding-preview/dev-flow.html (tap "Show dev notes"). Rules and per-screen spec: `DEV-GUIDELINES.md`.

## What's in this pack
| File | What it is |
|---|---|
| `FLOW.md` | **Source of truth.** Steps, exact copy, branching and rules. Build from this. |
| `index.html` | The working front-end reference: all screens, CSS and JS in one file. |
| `assets/` | Scene videos and posters, the logo, the Hyperliquid logo and the chibi Sui Yu avatar. |
| `DEV-HANDOFF.md` | This note: what's real, what's mocked, and what to wire up. |

## What's real in the preview vs. what you need to build
| Step | In the preview | Build for production |
|---|---|---|
| 1.1 Sign up | Validates email + code (4+ chars). `?promo=` / `?code=` prefills the code. | Send the real 8-digit email code. |
| 1.2 Email code | Accepts **any** 8 digits. | Verify the code server-side. It must last 15 min, or show the real expiry. |
| 2.2 Wallet | EIP-6963 detection, MetaMask deep link and address paste are real. | Same, plus WalletConnect/Privy later for email-login Hyperliquid users. |
| 3 Funds | **Real** Hyperliquid public API (`clearinghouseState` + `spotClearinghouseState`). | Keep it as is. Thresholds: <10 blocked, 10–99 warning, 100+ good. |
| 4 Approve | **Doesn't sign.** It goes straight to "You're all set". | Send ApproveAgent, then ApproveBuilderFee, then activate. On failure, go to the error screen. |
| Error screen | Static example (`#error`). | Show which steps actually succeeded. |

Preview-only bits to **remove** in production:
- The "Preview · no real sign-up…" footer.
- "Preview: what users see if activation fails".
- "Start the preview again".
- The "fill a test code" link.
- Test mode (`?test=1`): keep it on staging if useful, never on prod.

## Behaviour to keep
- **Progress saves on reload.** `sessionStorage` keys: `animas_screen`, `animas_email`, `animas_addr`, `animas_wallet` (mm/other/no). Routing is by hash (`#signup`, `#verify`, `#unlocked`, `#ready`, `#newwallet`, `#deposit`, `#wallet`, `#funds`, `#approve`, `#live`, `#error`).
- **Locked buttons.** "Next" on the setup guides stays locked until the tick box is ticked (`aria-disabled`). Approve stays disabled until the risk box is ticked.
- **Balance before signing.** The balance is checked before any signature is requested.
- **Exact custody sentence**, word for word: "Animas can place trades, but never withdraw. Your funds stay in your account, and you can withdraw anytime."
- **Wallet app nudges.** Most users arrive from Telegram links, which open in Telegram's in-app browser, and that can't sign.
  - On a phone with no wallet detected, the wallet screen shows "open this page in your wallet app's browser".
  - The approve screen shows "Open this page in your wallet app to approve", with a MetaMask deep link to `#approve` and a copy-link button.
- **Help link on every step.** The tracked Telegram link is in FLOW.md. The "No code?" button goes to the bot (`projektanimas_bot?text=/getcode`), not support.
- **"Go to dashboard"** → https://animas.azmth.ai/

## Design system (matches the main site and dashboard)
- **Colours:**
  - ink `#07050C`
  - plum `#3B0A5C`
  - panel `#110A1B`
  - lime `#DEEC1B`
  - gain `#22D27A`
  - down `#FF4D5E`
  - text `#F5F4FA`
  - mute `#B6AEC8`
  - dim `#6F6585`
- **Fonts:**
  - Work Sans for headings and body.
  - JetBrains Mono for buttons and labels (uppercase, .06em tracking).
  - Instrument Serif italic for the first line of each heading.
- **Headings:** italic serif line, then a 900-weight uppercase lime line.
- **Buttons:** pill-shaped. Lime for the main action, outlined for the secondary one.
- **Motion:**
  - Scene videos crossfade between screens.
  - The progress bar animates.
  - Confetti on "Free access unlocked" and on "You're all set".
  - The balance counts up.
  - The radar sweeps on the live screen.
  - `prefers-reduced-motion` turns all of these off.
- **Mobile first:** tested at 320, 390 and 430px and on desktop. No horizontal scroll, and tap targets are at least ~40px.

## Scene per screen (`SCENE` map in the JS)
| Screens | Asset |
|---|---|
| signup, verify | `scene-vault` (Sui Yu at the vault, 4K upscale with the jaw fixed, web 1440p) |
| unlocked | `scene-key` |
| ready, newwallet, deposit, wallet | `scene-wallet-hd` (Animas 2.0 teal holographic wallet, 1440p loop) |
| funds | `scene-charts` (portrait, HD) |
| approve, live | `scene-orb` (portrait, HD) |
| error | `scene-support` |

- Only one video loads at a time, and each has a `.jpg` poster.
- The speech-bubble avatar is `suiyu-chibi.webp`.

## Known backend issues (from FLOW.md)
1. `register` returns 500 "Animas service failed safely" on a valid, funded account.
2. The live app calls the `/dev/` API stage.
3. The `/coin/` link is a 404.
