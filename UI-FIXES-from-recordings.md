# Onboarding UI fixes (from Teetoro's recordings, 13 Dec)

The flow is much easier now. These fixes are about **visual priority**: the thing the user must do next has to be the loudest thing on the screen. Right now the real action is often a quiet button, and a generic "Continue" or "Check this address" looks more important.

## Rule for every screen
- **One lime filled button per screen.** It is the action that moves the user forward *right now*.
- Everything else is an outline button or a text link: Back, Cancel, alternatives, "Check again".
- **Locked state.** When a step needs a wallet action first (connect, approve, sign), "Continue" stays hidden or locked until that action succeeds. Then that action's button turns into "Continue".
- **Errors are never small grey or red mono text.** Use a red or amber box with an icon, what happened, and the next step as a button.

## Testnet staging flow
1. **Connect your wallet (biggest issue).**
   - Problem: "Connect MetaMask" is a flat dark box that looks like a label. "Check this address" below it looks like the main button, so users will paste instead of connecting.
   - Fix: make "Connect MetaMask" the lime filled button with the fox icon. Show detected wallets in the same style.
   - Fix: make "Or paste your address" a small secondary section with an outline "Check" button.
2. **Connect errors.**
   - Problem: "Request declined. Reconnect when ready." and "Connection interrupted…" are tiny red lines that are easy to miss.
   - Fix: put them in an amber box with a "Try again" button that re-opens MetaMask.
3. **MetaMask flags the staging domain as malicious** ("Malicious — flagged as unsafe"). Ask Blockaid to review it, or test on the real domain. Users will bounce off this warning.
4. **Unlocked screen.** "Try Binance or Bybit" looks like a full second option at the same size as the main path. Make it a small text link under the main button.
5. **Footer.** "Go to dashboard" in the footer competes with the main button. Remove it during setup, or make it plain grey text.

## Mainnet flow (modal with 5 sub-steps)
1. **Two progress bars at once.** The top Account / Wallet / Funds / Go live bar and the modal's Prepare / Address / API wallet / Fee / Review stepper are both visible. The top labels are also cut off. Keep one: hide the top bar while the modal is open, or show the 5 sub-steps inside "Wallet" on the top bar.
2. **Step 1 · Prepare.**
   - Fix: make the wallet choices (MetaMask / Another wallet / I'm new) big tiles like the preview. Right now they're small text pills.
   - Fix: the "I am signed in to the correct Hyperliquid account and have USDC…" tick box is tiny and sits right above a lime Continue. Make it a highlighted dashed box like the preview's tick boxes.
3. **Step 2 · Address.** "Connect wallet" is a small olive button, and "Continue" is the bright lime one. Users will press Continue first. Make "Connect wallet" the lime filled button, and hide Continue until connected.
4. **Step 3 · API wallet.**
   - Two lime buttons compete: "Create and approve API wallet" and "Continue". Keep only the create button lime until it's done, then show Continue.
   - The balance text "Shared balance. Minimum met. Some trades may be skipped at this balance." is important but plain grey. Put it in an amber note.
5. **Step 4 · Fee (most misleading).** The real action, "Connect wallet & approve", is a small outline button on the right. "Continue" is the big lime button. Swap them: "Approve 0.10% builder fee" lime, full width; Continue hidden until approved.
   - Also show the high-risk warning note here, *before* MetaMask opens: "Seeing a high-risk warning? That's normal for a new API wallet. Check the request says animas.azmth.ai." In the recording MetaMask showed a red "High-risk approval" with no warning from us first.
6. **Step 5 · Review.**
   - Problem: it's a long wall of small text. Users will scroll straight to the button, and the key points are buried.
   - Fix: pull 3 points to the top as big cards, the same style as the preview's CAN / NEVER cards:
     - **Animas CAN** place and close trades for you.
     - **Animas can NEVER** withdraw. "Animas can place trades, but never withdraw. Your funds stay in your account, and you can withdraw anytime." (exact sentence).
     - **Use a separate, dedicated Hyperliquid account.** Your own trades can interfere with Animas.
   - Fix: keep the full terms below in a collapsible "Read the full terms" section.
   - Fix: highlight the key numbers (72% drawdown pause, 0.10% builder fee) as pills.
   - Fix: drop the typed "ACTIVATE LIVE TRADING" if compliance allows; the two tick boxes already confirm it.
7. **Activation error.** "Animas service failed safely" shows as a tiny mono line inside an input-like box. Use the full error screen from the preview:
   - "Almost there. Hold tight"
   - ticks showing what already succeeded
   - "No trades were placed and your USDC hasn't moved"
   - [Try again] and [Message support] buttons
   - (That's also the backend `register` 500 bug.)

## Visual assets
- **Wallet background:** now the Animas 2.0 teal floating holographic wallet, sharp 1440p (`assets/scene-wallet-hd.mp4`).
- **Working mock-up of the fixed Review + Fee steps:** the preview's Go live screen (`#approve`) shows exactly the layout described in Mainnet points 4–6.
- **"Need help? Chat with Sui Yu":** fine as is. Keep it on every step.
