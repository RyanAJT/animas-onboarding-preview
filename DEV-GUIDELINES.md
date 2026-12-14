# Animas onboarding: UI guidelines for the devs (14 Dec)

**Clickable reference of YOUR current flow, with the fixes applied:**
https://ryanajt.github.io/animas-onboarding-preview/dev-flow.html

Tap **"Show dev notes"** at the top right to see a note on every screen. Add `?bal=25` or `?bal=3` to the URL to test other balances. Any email works, and any 8 digits work for the code.

The screens and their order are the same as your live mainnet build:

Register / Sign in → email code → dashboard → Connect exchange → Hyperliquid popup (Prepare → Address → API wallet → Fee → Review) → live / error.

Only the UI changes.

---

## 1. Rules for every screen
1. **One lime filled button per screen.** It is the thing the user must do *right now*.
   - Everything else is an outline button or a text link: Back, Cancel, alternatives, "Check again", "Explore first".
2. **Action first, Continue after.** On steps that need a wallet action (connect, approve, sign):
   - The action is the lime button.
   - When it succeeds, the action card turns green with a ✓ chip, and **Continue replaces the action button**.
   - Never show the action and Continue as two buttons at once.
3. **Back / Cancel are text links in one row** under the main button (← Back on the left, Cancel on the right). Not pill buttons.
4. **Errors are boxes, not lines.**
   - Use a red box (`.err`) with an icon, what happened in one sentence, and the next step.
   - Never a small grey or mono line like "Animas service failed safely".
   - A failed activation uses the full error screen (see `#error`).
5. **Warnings come before the wallet popup.**
   - The "Seeing a high-risk warning? That's normal…" note sits above the approve button on the Fee step.
6. **Important text is highlighted, not buried.**
   - Amber card: "Use a dedicated Hyperliquid account".
   - Pills: 0.10% fee, 72% drawdown pause.
   - USDC pill wherever USDC is mentioned.
   - CAN / NEVER cards on the review step.
7. **One progress bar at a time.**
   - Outside the popup: Account / Wallet / Funds / Go live.
   - Inside the Hyperliquid popup: a 1-of-5 bar with the step name.
   - Hide the top bar while the popup is open.
8. **Nothing is a dead end.**
   - "I'm new", "No / not sure" and "Binance / Bybit" open inline help instead of blocking.
9. **Help on every step.** Use the "Need help? Chat with us" bar:
   `https://t.me/suiyu_animas?text=hey%20Sui%20Yu%2C%20i%20need%20help%20with%20the%20registration%20%5Bweb%5D`
10. **Mobile first.** Check at 320, 390 and 430px:
    - no sideways scroll
    - tap targets ≥ 44px
    - nothing hidden behind floating elements

## 2. Screen by screen

| Screen | Lime button | Notes |
|---|---|---|
| Register | Create account | Register / Sign in tabs. Code box is optional, with a "No code? Get one free on Telegram" link. "See public performance" is a text link. Sign in hides the code box, and the button reads "Email me a sign-in code". |
| Email code | Verify code | One 8-digit box (`inputmode=numeric`, `autocomplete=one-time-code`). "Change", "Resend code" and "Check spam" are text. |
| Dashboard | Connect exchange | The only lime button while no exchange is connected. |
| Connect exchange | (tile) | Hyperliquid is the highlighted tile with a FREE tag. Binance and Bybit are smaller, with a "Subscription" tag; tapping them explains the subscription. |
| 1 · Prepare | Continue | Big equal tiles: MetaMask / Another wallet / I'm new. Q2 "Do you have USDC on Hyperliquid?" appears after a wallet answer. Then the amber dedicated-account card and the tick box. **Continue stays disabled** until: a wallet (not "I'm new") + Q2 Yes + the tick. |
| 2 · Address | Connect MetaMask (or "Connect wallet") | When connected: a green chip "MetaMask connected · 0x…", and Continue replaces the button. Declined: red error box plus "Try again". |
| 3 · API wallet | Create & approve in wallet | Balance first, with a meter: min 10, recommended 100. Under 10: the approve card is hidden and the box says how much more is needed. 10–99: amber "shared balance" note. "Check balance again" is a text link. |
| 4 · Fee | Approve in wallet | Pills "0.10% per filled trade" and "No monthly fee". The high-risk note sits **above** the button. |
| 5 · Review | Go live | CAN / NEVER cards, then the exact custody sentence, the dedicated-account card and the pills. Full terms in a collapsible section. Two tick boxes. Drop the typed "ACTIVATE LIVE TRADING" if compliance allows; if not, put it above Go live. |
| Live | Go to dashboard | Then "Chat with us on Telegram" as an outline button. |
| Error | Try again | Ticks show what already succeeded, then "No trades were placed and your USDC hasn't moved", then Message support. |

Copy that must stay word for word:
- "Animas can place trades, but never withdraw. Your funds stay in your account, and you can withdraw anytime."
- MetaMask is always paired with "or your preferred wallet" / "Another wallet".

## 3. Look (Animas 2.0)
- **Colours:**
  - ink `#07050C`
  - plum `#3B0A5C`
  - panel `#110A1B`
  - lime `#DEEC1B` (main buttons only)
  - gain `#22D27A`
  - down `#FF4D5E`
  - amber `#FFB020`
  - text `#F5F4FA`
  - mute `#B6AEC8`
  - dim `#6F6585`
  - The wallet scene uses the 2.0 teal / mint (`#97FCE4`) set.
- **Fonts:**
  - Work Sans for headings and body.
  - JetBrains Mono for buttons and labels (uppercase, .06em tracking).
  - Instrument Serif italic for the first line of each heading, then a 900-weight uppercase lime line.
- **Buttons:** pill-shaped, at least 54px tall. Lime filled for the main action; 1px outline for secondary ones.
- **Cards:**
  - Glass panel, 22px radius, hairline border.
  - Action cards have a lime border, which turns green when done.
- **Motion:**
  - Scene videos crossfade per screen.
  - The balance counts up.
  - Confetti on unlock and on live.
  - `prefers-reduced-motion` turns all of these off.
- **Assets:** all in `assets/`. The scene per screen is listed in `dev-flow.html` (`SCENE` map). The wallet steps use `scene-wallet-hd.mp4` (2560×1440, 6s seamless loop), the 2.0 orbit hologram. Keep it at 1440p and lightly compressed (CRF ~15): it is shown large on desktop and goes soft if re-encoded smaller.

## 4. Outside the UI (from the recordings)
- MetaMask flags the staging domain as "Malicious" and the builder-fee approval as "High-risk". Ask Blockaid to review both.
- `register` returns 500 "Animas service failed safely" on a valid, funded account.
- The live app calls the `/dev/` API stage.
