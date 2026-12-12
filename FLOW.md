# Animas sign-up flow (spec for the website build)

Live reference: https://ryanajt.github.io/animas-onboarding-preview/
Design is open: match the main site. This file fixes the steps, the copy that matters and the logic.

The flow has 4 steps behind one progress bar: Account → Wallet → Funds → Go live.

**Rules for the whole flow**
- Every screen has a "Need help? Chat with us" Telegram link (tracked): https://t.me/suiyu_animas?text=hey%20Sui%20Yu%2C%20i%20need%20help%20with%20the%20registration%20%5Bweb%5D
- Save progress on every screen (email, address, current step). A reload or a return visit resumes where the user left off.
- Show what's needed in the step where it's needed, not on a page before sign-up.
- No dead ends. Every error says what to do next.
- Build it as if users don't read: the "new user" path must be as prominent as the "ready" path, and important steps are gated by a tick or a real check.

## Step 1: Account
**1.1 Create your account**
- Fields: email and access code.
- `?promo=CODE` or `?code=CODE` in the link fills in the code box (visible and editable, never stored silently). Telegram, CoinMarketCap and promo codes all go in this one box.
- The button "Email me a sign-in code" stays disabled until the email is valid and the code has 4+ characters.
- Secondary button: "No code? Get one free on Telegram" → the bot.

**1.2 Check your email**
- "We sent an 8-digit code to {email}." Include a "Change" link back to 1.1.
- One box with `inputmode=numeric` and `autocomplete=one-time-code`. Strip spaces and other non-digits on paste.
- "Resend code" has a 30s countdown. Codes last 15 min; live codes currently die in under ~8, so fix that or say the real time.
- Add a "Not there? Check spam" hint.

**1.3 Free access unlocked**
- Shows the 4-step checklist with step 1 ticked and one button: "Continue to wallet setup". No dead-end "Done".
- No separate invite-code popup, and no route to the $99.99 page from the Free Hyperliquid option.

## Step 2: Wallet
**2.1 Two quick questions (no single "I'm ready" button)**
Users skim and tap the first big button, so make them answer concrete questions:
- Q1 "Which wallet do you use?" three equal-size options: [MetaMask] [Another wallet] [No wallet yet / not sure]. No wallet → 2.1a.
- Q2 appears after MetaMask or Another wallet: "Is there USDC in your Hyperliquid account?" [Yes, I deposited] [No / not sure]. No → 2.1b. Yes → 2.2.
- "Not sure" counts as No. The Q1 choice is saved: MetaMask users get the MetaMask deep link on 2.2, "Another wallet" users get a "copy this link into your wallet's browser" card instead.

**2.1a Get a wallet app**
- Steps: 1) Install MetaMask or your preferred wallet. 2) Create a new wallet. 3) Write the 12 recovery words on paper; Animas will never ask for them.
- Button: "Get MetaMask ↗".
- "Next: add USDC" stays locked until they tick "I've made my wallet and written down my recovery words." Then → 2.1b.

**2.1b Add USDC to Hyperliquid**
- Steps (kept short on purpose): 1) Withdraw USDC from your exchange on Arbitrum One. 2) Open Hyperliquid → Connect your wallet → Deposit, with a red "✕ Not 'Log in with email'" pill. 3) Deposit 10+ USDC (we recommend $100 so Animas can follow the strategy properly).
- Small grey line under the steps: "Wallet asks for a gas fee? Add a little ETH on Arbitrum." (Not a required step: sources disagree on whether Hyperliquid deposits need ETH gas.)
- USDC is shown as a lime pill wherever it appears.
- Button: "Open Hyperliquid ↗".
- "Next: connect my wallet" stays locked until they tick "I've deposited USDC on Hyperliquid with my wallet." Then → 2.2.
- "You can leave and come back. We'll remember where you were."
- Step 3's balance check still catches anyone who ticks without doing it.

**2.2 Connect your wallet**
- Detect browser wallets (EIP-6963) and list each one as a button.
- **On a phone with no wallet:** "Open in MetaMask app" deep link (`https://metamask.app.link/dapp/{host}{path}`), or your preferred wallet's browser.
- **In-app browsers (Telegram etc.):** if no wallet is detected on a phone, show above the options: "On your phone? Open this page in your wallet app's browser (e.g. MetaMask → Browser). Telegram's browser can't approve Animas later." Most users arrive from Telegram links.
- **Fallback:** paste a Hyperliquid address. Check it's 0x + 40 hex characters and show an inline error if not.
- **Email-login note:** "Signed up to Hyperliquid with email? That wallet can't connect yet." Link it to the wallet-app setup. Long term, support Privy/WalletConnect.

## Step 3: Funds (check BEFORE any signature)
- Read the balance from the Hyperliquid public API (`clearinghouseState` + `spotClearinghouseState` for Unified accounts) and show it with a meter.

| Balance | Message | Continue button |
|---|---|---|
| Under 10 USDC | "You need X more USDC (minimum 10)." | Hidden |
| 10–99 USDC | "You can start. We recommend 100 USDC so Animas can follow the strategy properly, but it's not a must." | Shown |
| 100+ USDC | "You're all set." | Shown |

- Meter: Min 10 marker, "Recommended 100". 100 is a recommendation only; 10 is the only hard minimum.

- Funding note: "Need more? Withdraw USDC on Arbitrum One, then deposit on Hyperliquid."
- Buttons: "Deposit on Hyperliquid ↗" and "Check again".

## Step 4: Go live
- **Before the button:** "Animas can place trades, but never withdraw. Your funds stay in your account, and you can withdraw anytime."
- **Warning note:** "Seeing a high-risk warning? That's normal for a new API wallet. Check the request says animas.azmth.ai." Also ask Blockaid to review the agent addresses.
- Risk preset (from the live app's review step) is preselected; keep it to one choice.
- **No wallet to sign with** (e.g. pasted an address inside Telegram's browser): show at the top "Open this page in your wallet app to approve. This browser has no wallet to sign with." with [Open in MetaMask app] (deep link to the approve step) and [Copy link for another wallet].
- Show the CAN / NEVER cards big: "Animas CAN place and close trades for you" (green) and "Animas can NEVER withdraw your funds. You can withdraw anytime." (red).
- Risk checkbox → "Approve in your wallet". This is 2 signatures in a row: ApproveAgent, then ApproveBuilderFee. Then activate. Drop the typed "ACTIVATE LIVE TRADING" phrase if compliance allows; the checkbox does the job.
- **Success:** "You're all set". The first trade can take a few hours; pause anytime. Main button "Go to dashboard" → https://animas.azmth.ai/ , then "Chat with us on Telegram", then a small "start again" link (preview only).
- **Failure:** an honest error screen.
  - Show everything that already succeeded (ticked).
  - Say no trades were placed and the USDC didn't move.
  - Buttons: "Try again" and "Message support".
  - Never show a bare "service failed".

## Known backend issues to fix alongside
1. `register` returns 500 "Animas service failed safely" on a valid, funded account.
2. The live app calls the `/dev/` API stage.
3. The `/coin/` link is a 404.
