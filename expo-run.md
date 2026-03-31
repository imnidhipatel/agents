---
description: Antigravity Terminal Workflow (Auto QR)
---

## Objective
Run Expo from the **Antigravity bottom terminal**, try **tunnel first**, fallback to **LAN**, and always get a **QR code to scan**.

---

## Execution Context

- All commands must run inside:
  **Antigravity → Bottom Terminal**
- Do NOT open external terminal
- Agent executes commands sequentially

---

## Step 1: Go to Project Root

cd <your-project-directory>

---

## Step 2: Install Dependencies

npm install

---

## Step 3: Ensure Ngrok is Installed

npm install -g @expo/ngrok

---

## Step 4: Ensure Expo Login

npx expo login

---

## Step 5: Start Expo (Tunnel First)

npx expo start --tunnel

---

## Step 6: Wait for Output

### Success Condition

Terminal shows:

› Metro waiting on exp://xxxx.exp.direct
› Scan the QR code

→ QR is visible in terminal or browser
→ Open Expo Go → Scan QR

---

## Step 7: Failure Detection

If terminal shows:

CommandError: failed to start tunnel
remote gone away

OR tunnel hangs for more than ~15–20 seconds

---

## Step 8: Auto Fallback (MANDATORY)

Stop current process:

Ctrl + C

Then run:

npx expo start

---

## Step 9: Ensure QR Visibility

If QR not visible in terminal:

Press:

Shift + W

→ Opens browser with QR

---

## Step 10: Network Enforcement

For LAN mode:

- Device and system must be on same WiFi
- If not working → switch to mobile hotspot

---

## Step 11: Hard Reset (If Needed)

npx expo start -c

---

## Step 12: Kill Stuck Ngrok (If Required)

ps aux | grep ngrok
kill -9 <process_id>

---

## Final Execution Logic (Agent Behavior)

1. Run tunnel
2. Detect failure OR timeout
3. Kill process
4. Switch to LAN
5. Ensure QR is visible
6. Do NOT stop until QR is available

---

## Success Criteria

- Expo server running
- QR code visible (terminal or browser)
- App successfully opens in Expo Go

---

## Command Flow (Strict Order)

cd <project>
npm install
npm install -g @expo/ngrok
npx expo login
npx expo start --tunnel

If failed:
Ctrl + C
npx expo start

---

## Non-Negotiables

- QR must be visible
- App must open on device
- Tunnel is optional, QR is mandatory

---