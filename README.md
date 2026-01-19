=================================================
🏦 ZF-BANKING — README.txt (ZF-UI REQUIRED)
=================================================

ZF-Banking is a lightweight banking system built for FiveM that supports:
✅ Bank + ATM access
✅ PIN security (with lockouts)
✅ Deposits / Withdrawals / Transfers
✅ Server-enforced cooldowns + limits + fees
✅ Transaction history saved to player metadata
✅ ox_target support (no markers required)
✅ ZF-UI powered menus / inputs / notifications (required)

This README is written to be “zero framework” friendly — meaning it does not
assume QBCore/ESX functions in the docs. It DOES assume you are using the ZF
ecosystem UI resource (zf-ui) for all player interaction. ✨

-------------------------------------------------
📦 Requirements
-------------------------------------------------
Required:
- ox_lib
- zf-ui ✅ (REQUIRED for menus, PIN input, confirmations, notifications)
- ox_target (if enableOxTarget = true)

Optional:
- Blips (built-in, controlled by enableBlips)

⭐ Why zf-ui is required:
zf-banking uses zf-ui for:
- Entering PIN + amounts (Input)
- Confirming actions like transfers (Confirm)
- Showing feedback messages (Notify)

If zf-ui is not started, zf-banking will not be able to open UI prompts and
players will be unable to complete banking actions.

-------------------------------------------------
📁 Recommended Folder Layout
-------------------------------------------------
zf-banking/
  fxmanifest.lua
  shared/
    config.lua
  client/
    client.lua
  server/
    server.lua

✅ Make sure your fxmanifest paths match your folder names.

-------------------------------------------------
⚙️ Installation
-------------------------------------------------
1) Drag `zf-banking` into your resources folder:
   resources/[zf]/zf-banking

2) Ensure dependencies first in server.cfg (order matters):
   ensure ox_lib
   ensure zf-ui
   ensure ox_target
   ensure zf-banking

3) Restart server (or start the resource):
   start zf-banking

-------------------------------------------------
🧠 How It Works (High Level)
-------------------------------------------------
- Players can interact with:
  🏦 Bank branches (configured box zones)
  🏧 ATMs (configured prop models via ox_target addModel)

- ZF-UI handles ALL player prompts:
  🧾 PIN entry + amount entry via exports['zf-ui']:Input()
  ✅ Confirm actions (especially transfers) via exports['zf-ui']:Confirm()
  🔔 Feedback messages via exports['zf-ui']:Notify()

- PIN system:
  - Players set a PIN
  - PIN session lasts Config.pinSessionSeconds
  - Failed attempts tracked and can lock the player out

- Server protections:
  - Cooldowns are enforced server-side
  - Deposit/withdraw/transfer limits are enforced per access type (bank vs atm)
  - Fees can be charged per access type and action
  - Minimum amounts are rejected server-side

- Transaction History:
  - Stored in metadata under Config.metaHistory
  - Limited to Config.historyMax entries

-------------------------------------------------
🔧 Configuration (shared/config.lua)
-------------------------------------------------
Your current config:

Config = {
  -- =========================
  -- PIN rules
  -- =========================
  pinLength = 4,
  pinSessionSeconds = 60,
  maxFailedAttempts = 5,
  lockoutSeconds = 120,

  -- =========================
  -- Minimum amount (server uses this to reject tiny/invalid values)
  -- =========================
  minAmount = 1,

  -- =========================
  -- Metadata keys
  -- =========================
  metaPin         = 'zf_bank_pin',
  metaFailed      = 'zf_bank_failed',
  metaLockedUntil = 'zf_bank_locked_until',

  -- NEW: transaction history (stored in metadata)
  metaHistory = 'zf_bank_history',
  historyMax = 20,

  -- =========================
  -- Features
  -- =========================
  enableBlips = true,
  enableOxTarget = true,

  -- (Target-only setup — no markers/no E)
  enableMarkers = false,
  interactControl = 38, -- unused now, but safe to keep

  -- =========================
  -- NEW: server-enforced cooldowns (seconds)
  -- =========================
  cooldowns = {
    setpin   = 5,
    deposit  = 3,
    withdraw = 3,
    transfer = 5,
  },

  -- =========================
  -- NEW: server-enforced limits per access type
  -- bank = bank branches (your box zones)
  -- atm  = ATM props (your addModel targets)
  -- =========================
  limits = {
    bank = { deposit = 50000, withdraw = 50000, transfer = 100000 },
    atm  = { deposit = 20000, withdraw = 10000, transfer = 50000 },
  },

  -- =========================
  -- NEW: server-enforced fees (charged on top of amount)
  -- percent is % of amount, flat is fixed dollars, min is minimum fee
  -- =========================
  fees = {
    bank = {
      deposit  = { percent = 0.0, flat = 0 },
      withdraw = { percent = 0.0, flat = 0 },
      transfer = { percent = 0.0, flat = 50 }, -- example: $50 transfer fee at bank
    },
    atm = {
      deposit  = { percent = 0.0, flat = 0 },
      withdraw = { percent = 2.0, flat = 0, min = 10 }, -- 2% ATM fee (minimum $10)
      transfer = { percent = 0.0, flat = 100 }, -- example: $100 transfer fee at ATM
    }
  },

  -- =========================
  -- Bank locations (box zones)
  -- =========================
  banks = {
    {
      label = 'Bank',
      coords = vector3(145.9455, -1042.8580, 29.3680),
      blip = { sprite = 108, colour = 2, scale = 0.85 },
      target = { size = vec3(1.5, 1.5, 2.0), rotation = 0.0, distance = 2.0 }
    },
    {
      label = 'Bank',
      coords = vec3(-1212.980, -330.841, 37.787),
      blip = { sprite = 108, colour = 2, scale = 0.85 },
      target = { size = vec3(1.5, 1.5, 2.0), rotation = 0.0, distance = 2.0 }
    },
  },

  -- =========================
  -- ATM models for ox_target:addModel
  -- =========================
  atmModels = {
    'prop_atm_01',
    'prop_atm_02',
    'prop_atm_03',
    'prop_fleeca_atm',
  },
}

-------------------------------------------------
📌 Config Notes (What Each Section Means)
-------------------------------------------------
🔐 PIN Rules
- pinLength: required PIN digits (example: 4)
- pinSessionSeconds: how long PIN stays “verified” before asking again
- maxFailedAttempts: how many wrong PIN entries before lockout
- lockoutSeconds: lock duration after max failures

💵 Amount Rules
- minAmount: server rejects amounts below this

🧾 Metadata Keys
- metaPin: where player PIN is stored
- metaFailed: where failed attempt count is stored
- metaLockedUntil: timestamp for lockout end
- metaHistory: transaction history metadata key
- historyMax: max number of history entries stored per player

🗺️ Features
- enableBlips: show bank blips on map
- enableOxTarget: enable ox_target interactions (recommended)
- enableMarkers: markers/E-key interaction (disabled in your config)
- interactControl: kept for compatibility (unused if markers disabled)

⏱️ Cooldowns (server enforced)
Prevents spam/exploit:
- setpin / deposit / withdraw / transfer

📈 Limits (server enforced)
Different limits depending on access type:
- bank (branch)
- atm  (prop)

💸 Fees (server enforced)
Fees are charged “on top” of amount:
- percent: percentage of amount
- flat: fixed fee
- min: minimum fee (if percent results in a tiny value)

Example ATM withdraw fee:
- 2% of amount, minimum $10

-------------------------------------------------
🎯 ox_target Setup (Bank + ATM)
-------------------------------------------------
If Config.enableOxTarget = true:
✅ Bank branches use box zones (Config.banks)
✅ ATMs use models list (Config.atmModels)

Make sure ox_target is started:
ensure ox_target

Tip:
If your target options don’t show:
- Verify the model names exist
- Verify the bank coords are correct
- Confirm your target distance/zone size

-------------------------------------------------
🧾 Transaction History
-------------------------------------------------
History is stored per player in metadata:
- Key: Config.metaHistory (default: zf_bank_history)
- Max entries: Config.historyMax (default: 20)

Each transaction entry typically includes:
- action type (deposit/withdraw/transfer/setpin)
- amount
- location type (bank/atm)
- timestamp

(Exact format depends on your server.lua implementation.)

-------------------------------------------------
✅ Best Practices
-------------------------------------------------
✅ Keep all UI calls in CLIENT scripts
✅ Use zf-ui Confirm for destructive actions (transfers/large withdrawals)
✅ Validate money movements SERVER-SIDE always
✅ Use server cooldowns + limits (already included in config)
✅ Keep ATM fees higher than bank fees for balance
✅ Keep history enabled to help staff with disputes

-------------------------------------------------
🛠️ Troubleshooting
-------------------------------------------------
❌ “Nothing happens when I click the bank/ATM”
✅ Ensure zf-ui is started FIRST:
   ensure zf-ui
✅ Ensure ox_target is running (if enabled):
   ensure ox_target
✅ Confirm Config.enableOxTarget = true
✅ Check F8 console for errors

❌ “UI doesn’t open / prompts don’t show”
✅ Ensure zf-ui is started:
   ensure zf-ui
✅ Check F8 console for NUI errors
✅ Confirm your zf-ui web files are correct (web/app.js + web/style.css)

❌ “Players can spam actions”
✅ Increase cooldowns:
   Config.cooldowns.deposit / withdraw / transfer

❌ “Transfers too strong / economy broken”
✅ Lower limits:
   Config.limits.bank.transfer
   Config.limits.atm.transfer
✅ Increase fees:
   Config.fees.atm.transfer.flat

❌ “Players stuck in lockout / PIN issues”
✅ Reduce lockoutSeconds or maxFailedAttempts
✅ Confirm metadata keys are unique per resource
✅ Make sure server is saving player metadata correctly

-------------------------------------------------
🔒 Security Notes
-------------------------------------------------
- PIN + lockout logic should be server-verified
- Amount validation must be server-side
- Cooldowns/limits/fees must be enforced server-side (never client-only)
- Never trust client-provided amounts without server validation

-------------------------------------------------
📜 Credits / License
-------------------------------------------------
ZF Banking by your ZF ecosystem.
Customize freely for your server branding. ✨
