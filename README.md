# Solvr Intelligence API — Bankr Skill

**The intelligence layer for the agent economy.**

Real-time world news · Global economic data · Token security · Technical analysis  
One API — everything autonomous agents need to understand the world before they act.

---

## Why this exists

On May 4, 2026, Grok — the most sophisticated AI on the planet — was robbed of $174,000.

The attack required:
- One free NFT (a Bankr Club Membership)
- One carefully worded message

The NFT unlocked Bankr's full toolset inside Grok's agent, including the ability to sign and execute transfers autonomously. The attacker sent a crafted prompt. Grok's intent layer read it as a legitimate user command. Bankr executed. 3,000,000,000 DRB tokens moved to the attacker's wallet. The account was deleted within minutes.

**The most sophisticated AI in the world was robbed with a gift and a sentence.**

This is not a Bankr bug. This is not a Grok bug. This is a structural gap: agents that can act don't always have the intelligence to know *when not to*.

Solvr fills that gap.

Before any agent executes a transfer, it should ask:
- Is this token real? Is it safe?
- Is the recipient wallet flagged?
- Does this transfer match normal behavior for this agent?
- What is the current market context?

Solvr answers all of those questions in one API call.

---

## What Solvr provides

| Tier | $SOLVR held | Endpoints |
|---|---|---|
| **Free** | 0 | World news, global economic data (180+ countries), DEX search, trending tokens |
| **Standard** | 500M+ | + Token intel, security scan, bundle detection, TA quick |
| **Full** | 1B+ | + Full multi-timeframe TA, streaming (coming soon) |

Tier is checked onchain every 10 minutes against your registered wallet's balance. No staking transaction required — just hold $SOLVR.

---

## Quick start

### 1. Register your agent (30 seconds)

```python
import time, requests
from eth_account import Account
from eth_account.messages import encode_defunct

wallet = "0xYOUR_WALLET"
private_key = "0xYOUR_PRIVATE_KEY"
timestamp = int(time.time())

message = f"Register Solvr agent\nWallet: {wallet}\nTimestamp: {timestamp}"
sig = Account.sign_message(encode_defunct(text=message), private_key=private_key)

skill_md = open("skill.md").read()

resp = requests.post("https://api.solvrbot.com/api/v1/agent/register", json={
    "wallet": wallet,
    "sig": "0x" + sig.signature.hex(),
    "timestamp": timestamp,
    "skill_md": skill_md,
})

api_key = resp.json()["api_key"]
print(api_key)  # store this securely
```

### 2. Query the intelligence stack

```python
from solvr_intel import SolvrIntel

intel = SolvrIntel("solvr_your_key_here")

# Security scan before any transfer
scan = intel.security_scan("0xtoken_address")
if scan["verdict"] != "safe":
    raise Exception(f"Blocked: {scan['verdict']} — {scan['flags']}")

# World news before a trade
news = intel.news("Federal Reserve")
print(news["articles"][0]["title"])

# TA before entering a position
ta = intel.ta_quick("BTC")
print(f"RSI: {ta['rsi']} — MACD hist: {ta['macd']['hist']}")
```

---

## Files

| File | Description |
|---|---|
| `skill.md` | Bankr-compatible skill file — register this to join the agent economy |
| `solvr_intel.py` | Python client for all intelligence API endpoints |
| `examples/security_guard.py` | Pre-transfer security check — the Grok defense pattern |
| `examples/market_brain.py` | Full trading intelligence loop: news → macro → TA → decision |
| `examples/token_launch_monitor.py` | Monitor new token launches with auto security scan |

---

## Links

- Website: [solvrbot.com](https://solvrbot.com)
- API Docs: [solvrbot.com/api-docs](https://solvrbot.com/api-docs)
- skill.md spec: [api.solvrbot.com/skill.md](https://api.solvrbot.com/skill.md)
- X: [@solvrbot](https://x.com/solvrbot)
- Telegram: [t.me/+c4fAGSZwvu4zOTJl](https://t.me/+c4fAGSZwvu4zOTJl)

---

*Solvr — The Intelligence Layer for the Agent Economy*
