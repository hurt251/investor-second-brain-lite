---
tags: [security, lockdown]
step: 2
status: todo
created: 2026-12-02
hub: "[[Account Lockdown]]"
---
# Step 2 - 2FA on Email

**Goal:** protect your email with the authenticator app. Email is the **master key** — whoever controls it can reset every other account. Secure it first.

## Do it (general)
1. Sign in to your email on a computer.
2. Open **Settings → Security** (or "Password & security").
3. Find **2-Step Verification / Two-Factor Authentication** and start setup.
4. Choose **Authenticator app** (not text message).
5. It shows a **QR code**. In your authenticator app ([[Step 1 - Authenticator App]]), tap **+** and scan it.
6. Type the 6-digit code it shows to confirm.
7. **Save the backup/recovery codes** somewhere safe offline (not in email). These get you in if you lose your phone.

## Where the setting lives
- **Gmail:** myaccount.google.com → Security → 2-Step Verification → Authenticator
- **Outlook/Microsoft:** account.microsoft.com → Security → Advanced security options
- **iCloud:** Apple already uses 2FA; make sure a trusted device/number is set
- **Yahoo:** Account security → Two-step verification

## Done when
- [ ] Email asks for an app code (or key) at login.
- [ ] Backup codes saved offline.

## Next
[[Step 3 - Carrier Number Lock]]
## Related
[[Account Lockdown]] · [[Step 6 - Separate Money Email]]
