# Password Strength Checker

Real-time password entropy calculator with RTX 4090 crack time estimation. Built to understand the math behind password security and detect common attack patterns.

[**Live Demo**](https://brucee-ee.github.io/password-strength-checker/) *(enable GitHub Pages to activate)*

---

## What It Does

Analyzes password strength in real-time by calculating Shannon entropy based on character pool size, estimates crack time against modern GPU hardware (RTX 4090 @ 100 billion MD5 hashes/sec), and detects common patterns attackers exploit.

---

## Features

**Entropy Calculation**  
Calculates bits of entropy based on character diversity (lowercase, uppercase, numbers, special chars). Formula: `length × log₂(pool_size)`

**Crack Time Estimation**  
Estimates time to brute force the password using RTX 4090 specs (100 billion MD5 hashes per second). Shows realistic timescales from "instant" to scientific notation for strong passwords.

**Pattern Detection**  
- L33t speak substitutions (P@ssw0rd)
- Sequential characters (abc, 123)
- Keyboard patterns (qwerty, asdf)
- Repeated characters (aaa, 111)
- Birth years (1999, 2024)
- Common words (password, admin, login)

**Visual Feedback**  
Color-coded strength bar (weak → very strong) and live character type validation.

---

## Why These Metrics Matter

**Entropy** is the measure of unpredictability. A password with 50 bits of entropy has 2^50 possible combinations. More entropy = exponentially harder to crack.

**RTX 4090 benchmark** represents real-world attack capability. Professional attackers use GPU clusters that can test billions of password combinations per second. This tool shows how long your password would survive against modern hardware.

**Pattern detection** catches common mistakes. Attackers use dictionaries + rules engines that know about l33t speak, years, and keyboard patterns. A password that looks random to humans might be trivial for an attacker's ruleset.

---

## Technical Implementation

- Pure vanilla JavaScript (no frameworks)
- Shannon entropy: `H = L × log₂(N)` where L = length, N = character pool
- Crack time: `2^H / hash_rate` where hash_rate = 100 billion/sec
- Pattern matching via regex

---

## Try It

**Weak passwords:**
- `password` → instant crack
- `P@ssw0rd` → l33t speak detected
- `Summer2024` → year pattern detected

**Strong password:**
- `aB3$xK9#mN2!qW` → 80+ bits entropy, centuries to crack

---

## Setup

```bash
git clone https://github.com/Brucee-ee/password-strength-checker
cd password-strength-checker
open index.html  # or python -m http.server
```

---

## What I Learned

Building this clarified why password managers generate 16+ character random strings. A 12-character password with mixed case + numbers + symbols has ~70 bits of entropy. That's 1,180,591,620,717,411,303,424 combinations. Even at 100 billion hashes/sec, that's 374 years to brute force.

But if that password is "Password123!", it has common patterns and dictionary words. A smart attacker's ruleset would try that in seconds.

Entropy alone isn't enough. You need entropy *and* no predictable patterns.

---

## Author

Luke Brace  
CS @ Swansea University  
[GitHub](https://github.com/Brucee-ee) | [LinkedIn](https://www.linkedin.com/in/luke-brace-3a3aa32b6/)
