# Self-Check: Comparing Authentication Methods

Five questions to test whether the ideas in this project actually stuck. Answer from memory first, then check the answer underneath.

## Question 1

A user's password leaks in a breach. They use the same password on a site that also asks for a TOTP code from an authenticator app. Can the attacker log in — and what exactly does the second factor add?

<details>
<summary>Answer</summary>

No — not with the password alone. The TOTP code is generated on the user's phone from a secret the attacker does not have, and it changes every 30 seconds, so a leaked password is no longer enough on its own. That is the whole point of a second factor: it should be something the attacker does not have *even after* stealing the first factor. If both factors can be stolen in the same breach, the second factor is not really a second factor.
</details>

## Question 2

Two users both use MFA. One gets codes by SMS, the other uses a passkey. An attacker builds a fake login page and tricks both into entering their credentials. Who is in trouble — and why?

<details>
<summary>Answer</summary>

The SMS user is in trouble; the passkey user is probably fine. An SMS code can be typed into a fake page just like a password, so phishing still works — the attacker just relays the code in real time. A passkey is bound to the real site's address, so it simply will not work on the fake page. That is the difference between MFA that *adds a step* and MFA that is *phishing-resistant*: not all second factors protect against the same attack.
</details>

## Question 3

An attacker steals a user's session token. The token expires in 15 minutes and can be revoked. What limits the damage — and what would make it worse?

<details>
<summary>Answer</summary>

Three things limit it: the **expiry** (15 minutes, then it stops working), the **revocation** (an admin can kill it immediately instead of waiting), and the **scope** (it only lets the attacker do what that user could do). What would make it worse is a token that never expires, cannot be revoked, or carries admin rights it does not need. A stolen token is a stolen key — the question is always how long it works for and how many doors it opens.
</details>

## Question 4

A banking app logs you out after 15 minutes of doing nothing. A hobby forum keeps you logged in for a month. Both are reasonable — why?

<details>
<summary>Answer</summary>

Because the cost of a stolen session is completely different. On a banking app, 15 minutes of access to someone else's money is a disaster, so a short session is worth the annoyance. On a hobby forum, the worst case is someone posting as you — annoying, but not worth logging everyone out every day. Session length is a trade-off between security and convenience, and the right answer depends on what is at stake, not on a single rule for every app.
</details>

## Question 5

A user loses the phone with their authenticator app. The site's recovery path is "we email you a reset link." What is weak about that — and what would be better?

<details>
<summary>Answer</summary>

The recovery path is now only as strong as the email account — and email is usually protected by just a password, sometimes the same password that was already a problem. An attacker who controls the email can reset everything. Better options are backup codes stored safely when MFA is set up, a second registered device, or a recovery process that takes time and checks identity properly. The rule is simple: recovery must not be the easy way around the security you just built.
</details>

## Spot the mistake

A teammate says: "We added MFA, so passwords don't matter anymore — users can pick anything." What is wrong with that?

<details>
<summary>Answer</summary>

MFA makes a stolen password less useful, but it does not make passwords irrelevant. A weak password is still the first thing an attacker tries, and if the second factor is SMS — which can be phished or intercepted — the password is doing most of the work anyway. Worse, users who hear "passwords don't matter" reuse one password everywhere, so a breach somewhere else hands the attacker the first factor for free. MFA is a second lock on the door, not a reason to leave the first one open.
</details>

## Scoring yourself

- **5–6 right:** You understand the trade-offs — what each method fixes, what it does not fix, and where the weak point moves to. Try ranking the methods for a hospital system versus a hobby project and see what changes.
- **3–4 right:** Solid. Re-read the part you missed — phishing resistance and recovery are the two ideas people get wrong most often.
- **0–2 right:** Re-read the comparison table in the README, then ask of each method: what does the attacker need to steal, and what happens when they steal it? That question is the whole project in one sentence.
