---
tags: [security, 2fa]
created: 2026-12-02
hub: "[[Security]]"
---
# 2FA Methods Compared

**2FA (two-factor authentication)** = something you know (password) + something you have (phone, key). Some kinds are much stronger than others.

| Method | Strength | Weakness |
|---|---|---|
| **Hardware key / passkey** (YubiKey, phone passkey) | ⭐⭐⭐⭐⭐ Phishing-proof | Costs ~$25–50 for a key; need a backup |
| **Authenticator app** (Google Authenticator, Authy) | ⭐⭐⭐⭐ | Can still be phished if you type the code into a fake site |
| **Push approval** ("Was this you? Yes/No") | ⭐⭐⭐ | "MFA fatigue": attackers spam prompts until you tap yes |
| **Text message (SMS)** | ⭐⭐ | SIM swap steals it  |
| **Email code** | ⭐⭐ | Only as safe as the email |
| **No 2FA** | ⭐ | One leaked password = account gone |

## Passkeys
- A newer login that replaces passwords with a key stored on your phone/computer, unlocked by face or fingerprint. Can't be phished. Use it wherever offered.

## Rules
- Use the strongest method each site offers, at least an app ([[Step 1 - Authenticator App]]).
- Save backup codes offline.
- Never approve a push prompt you didn't trigger.

## Related
[[Security]] · [[Account Lockdown]]
