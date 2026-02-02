# Bitcoin Self-Custody Guide
## Take Control of Your Financial Sovereignty

---

# Introduction

If you own Bitcoin on an exchange, you don't really own Bitcoin. You own an IOU from a company that might freeze your account, get hacked, or go bankrupt.

This guide teaches you how to actually own your Bitcoin.

---

# Chapter 1: Why Self-Custody Matters

## The Hard Lesson of History

- **Mt. Gox (2014):** 850,000 BTC lost. Users waited 10 years for partial recovery.
- **QuadrigaCX (2019):** Founder "died" with the keys. $190M gone.
- **FTX (2022):** $8 billion in customer funds vanished overnight.

These aren't edge cases. They're the pattern.

## "Not Your Keys, Not Your Coins"

When your Bitcoin is on an exchange:
- They control the private keys
- They can freeze your account at any time
- They're a target for hackers
- They're subject to government seizure
- They can go bankrupt and take your coins with them

When you self-custody:
- You hold the private keys
- No one can freeze your funds
- No single point of failure
- You are sovereign

## The Tradeoff

Self-custody means you're responsible. There's no "forgot password" button. If you lose your keys, your Bitcoin is gone forever.

This guide teaches you to manage that responsibility safely.

---

# Chapter 2: Understanding Bitcoin Security

## Public Keys vs Private Keys

Think of it like email:
- **Public key** = your email address (safe to share)
- **Private key** = your email password (never share)

Your Bitcoin address is derived from your public key. Anyone can send Bitcoin to it. But only your private key can spend it.

## Seed Phrases (Recovery Phrases)

Your seed phrase is 12 or 24 words that encode your private key. Example:

```
abandon ability able about above absent absorb abstract absurd abuse access accident
```

**This IS your Bitcoin.** Anyone with these words controls your funds. Protect them like cash.

## How Wallets Work

A "wallet" doesn't store Bitcoin. Bitcoin lives on the blockchain. A wallet stores your private keys and lets you sign transactions.

Types:
- **Hot wallet:** Connected to internet (convenient, less secure)
- **Cold wallet:** Never touches internet (inconvenient, more secure)

## Common Attack Vectors

1. **Phishing:** Fake sites that steal your seed phrase
2. **Malware:** Keyloggers, clipboard hijackers
3. **Social engineering:** People tricking you into revealing keys
4. **Physical theft:** Someone finds your backup
5. **SIM swapping:** If you use SMS 2FA (don't)

---

# Chapter 3: Choosing a Wallet

## Hot Wallets (For Small Amounts)

Use for daily spending, small amounts you can afford to lose.

**Mobile:**
- **Muun** — Simple, Lightning integrated
- **Blue Wallet** — More features, open source
- **Phoenix** — Lightning-native

**Desktop:**
- **Sparrow** — Advanced features, privacy focused
- **Electrum** — Veteran, reliable

## Cold Wallets (For Savings)

Use for long-term holdings. These devices keep your keys offline.

### Hardware Wallet Comparison

| Device | Price | Pros | Cons |
|--------|-------|------|------|
| **Ledger Nano S Plus** | $79 | Affordable, wide support | Closed source firmware |
| **Ledger Nano X** | $149 | Bluetooth, more storage | Bluetooth = attack surface |
| **Trezor Model One** | $69 | Open source, affordable | Smaller screen |
| **Trezor Model T** | $219 | Touchscreen, open source | Pricey |
| **Coldcard Mk4** | $150 | Air-gapped, Bitcoin-only | Steeper learning curve |
| **BitBox02** | $150 | Open source, simple | Less known brand |

### My Recommendation

- **Beginners:** Trezor Model One or Ledger Nano S Plus
- **Privacy-focused:** Coldcard
- **Balance of UX/security:** Trezor Model T or BitBox02

---

# Chapter 4: Setting Up Your Hardware Wallet

## Before You Start

1. Buy directly from manufacturer (never Amazon/eBay)
2. Check tamper-evident packaging
3. Prepare a pen and paper (not digital)
4. Find a private location

## Step-by-Step Setup

### 1. Unbox and Connect

Connect device to computer. Install manufacturer's app:
- Ledger: Ledger Live
- Trezor: Trezor Suite
- Coldcard: Can use Sparrow Wallet

### 2. Create New Wallet

Select "Create new wallet" (never "Restore" on a new device).

The device will generate your seed phrase.

### 3. Write Down Your Seed Phrase

**CRITICAL:**
- Write on paper with pen (not digital)
- Double-check every word
- Write clearly
- Number the words (order matters)

**NEVER:**
- Take a photo
- Store in cloud
- Type into computer
- Share with anyone

### 4. Verify Your Backup

The device will quiz you on your seed words. Pass this test.

### 5. Set a PIN

Choose a strong PIN (6-8 digits). Don't use birthdays or obvious patterns.

### 6. Receive a Small Test Amount

Send a tiny amount (e.g., $10 of BTC) to your new wallet. Verify it arrives.

### 7. Test Your Recovery

**Before putting real money in:**
1. Reset the device to factory settings
2. Restore from your seed phrase
3. Verify the same addresses appear
4. Your test funds should still be there

If this works, your backup is good.

---

# Chapter 5: Backup Strategies

## Paper Backups

**Do:**
- Use quality paper
- Write clearly
- Store in waterproof container
- Keep in secure location (safe, safety deposit box)

**Don't:**
- Use printer (digital memory)
- Laminate directly on paper (can damage)
- Store only one copy

## Metal Backups

Paper burns. Metal doesn't (mostly).

**Options:**
- **Cryptosteel Capsule** (~$80)
- **Billfodl** (~$90)
- **DIY steel washers** (~$20)

Stamp or assemble your seed words in metal. Survives fire and flood.

## Geographic Distribution

Don't keep all copies in one location.

**Example setup:**
- Copy 1: Home safe
- Copy 2: Safety deposit box
- Copy 3: Trusted family member (sealed envelope)

## Testing Your Backup

Every 6-12 months:
1. Retrieve your backup
2. Verify words are readable
3. Consider restoring on a test device

---

# Chapter 6: Advanced Security

## Passphrase (25th Word)

Most wallets support an extra passphrase that creates an entirely different wallet. Benefits:

- Same seed phrase, different wallet
- Plausible deniability (duress wallet)
- Extra layer of security

**Warning:** If you forget the passphrase, funds are lost. No recovery.

## Multisig (Multi-Signature)

Require multiple keys to spend. Example: 2-of-3 multisig needs any 2 of 3 keys.

**Benefits:**
- No single point of failure
- Can distribute keys geographically
- Robbery protection

**Tradeoffs:**
- More complex setup
- All cosigners need coordination
- Harder inheritance

**Services:**
- Unchained Capital (collaborative custody)
- Casa (managed multisig)
- DIY with Sparrow Wallet

## Air-Gapped Signing

Never connect your signing device to any network.

**How it works:**
1. Create transaction on online computer
2. Transfer via SD card or QR code
3. Sign on offline device
4. Transfer signed transaction back
5. Broadcast

**Coldcard supports this natively.**

---

# Chapter 7: Inheritance Planning

## The Problem

If you die, your Bitcoin might die with you.

- Family doesn't know it exists
- Family knows but can't access it
- Family can access but doesn't understand

## Solutions

### Option 1: Detailed Instructions

Create a document explaining:
1. That you own Bitcoin
2. Approximate value
3. Where to find seed backup
4. How to restore and access
5. Who to contact for help (not the keys)

Store with your will or in secure location heirs can access.

### Option 2: Lawyer/Executor Instructions

- Inform executor that crypto assets exist
- Provide sealed instructions separately
- Consider a "letter of wishes" (non-binding guide)

### Option 3: Multisig with Heir

- 2-of-3 setup
- You hold 2 keys
- Heir holds 1 key
- On your death, heir + lawyer can recover

### Option 4: Time-locked Recovery

Technical solutions exist where funds become accessible to heirs after inactivity period. Complex but elegant.

## What NOT to Do

- Don't share seed phrase while alive (unless multisig)
- Don't trust a single lawyer with full access
- Don't assume heirs will figure it out

---

# Chapter 8: Operational Security

## Privacy Considerations

**Why privacy matters:**
- Bitcoin is traceable by default
- $5 wrench attack (robbery)
- Future regulatory risk

**Practices:**
- Don't share your stack size
- Use new addresses for each receive
- Consider CoinJoin for large moves
- Run your own node (verify privately)

## Buying Bitcoin Privately

- Cash via Bitcoin ATMs (some KYC-free under limits)
- Peer-to-peer: Bisq, HodlHodl, RoboSats
- Mining (long-term, not practical for most)

## Avoiding Social Engineering

- No one legitimate asks for your seed phrase
- Be skeptical of "support" contacts
- Verify URLs carefully
- Don't click links in emails about crypto

## Physical Security

- Don't advertise you own Bitcoin
- Secure your home
- Consider what you'd do if threatened
- Decoy wallet with small amount (duress)

---

# Appendix A: Security Checklist

## Basic (Do This Now)
- [ ] Hardware wallet purchased from manufacturer
- [ ] Seed phrase written on paper
- [ ] Seed phrase verified via restore test
- [ ] Strong PIN set
- [ ] Backup stored securely

## Intermediate
- [ ] Metal backup created
- [ ] Second backup in different location
- [ ] Passphrase added (optional)
- [ ] Small hot wallet for daily use
- [ ] Majority in cold storage

## Advanced
- [ ] Multisig setup considered
- [ ] Inheritance plan documented
- [ ] Own node running
- [ ] Privacy practices implemented
- [ ] Regular backup verification scheduled

---

# Appendix B: Glossary

**Address:** String of characters where Bitcoin can be received
**Cold storage:** Keeping keys offline
**Hot wallet:** Wallet connected to internet
**Multisig:** Multiple signatures required to spend
**Private key:** Secret that controls your Bitcoin
**Public key:** Derived from private key, used to receive
**Seed phrase:** 12-24 words encoding your private key
**UTXO:** Unspent transaction output (a "coin")

---

# Appendix C: Resources

**Learning:**
- bitcoin.org
- learnmeabitcoin.com
- bitcoiner.guide

**Wallets:**
- sparrowwallet.com
- bluewallet.io
- trezor.io
- ledger.com
- coldcard.com

**Privacy:**
- bitcoinprivacy.guide
- kycp.org (know your coin privacy)

---

*This guide is for educational purposes. Not financial advice. Always do your own research.*

**© 2026 MoneyMaker Digital**
