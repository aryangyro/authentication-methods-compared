# Glossary

Terms you will meet in this repo and in real authentication systems, in plain English. The `README.md` explains the big ideas (passwords, tokens, MFA) in full — this file is the quick reference for the words around them.

---

## Adaptive authentication

Authentication that changes how much proof it asks for depending on the risk. A login from your usual laptop at work might need just a password, while the same account logging in from a new country at 3 a.m. gets asked for a second factor. The system adapts to the situation instead of treating every login the same.

## Adversary-in-the-middle (AiTM) attack

An attack where someone sits between you and the real login page, relaying everything in real time. You type your password (and even your MFA code) into what looks like the real site, the attacker passes it straight to the real site, and logs in as you. Phishing-resistant MFA (hardware keys) stops this, because the key checks the real domain before it signs anything.

## Attestation

Proof that an authenticator (like a security key) is what it claims to be. When you register a key, the key can send a signed statement about its make and model, so the server knows you registered a genuine hardware key and not a piece of software pretending to be one.

## Authenticator

Anything that produces or holds proof of who you are: an authenticator app, a hardware security key, your phone's fingerprint reader. The word is used a lot in standards like WebAuthn, where "authenticator" means the device doing the proving.

## Bearer token

A token that works for whoever holds it — like a concert ticket. If you show it, you get in, and nobody checks whether you are the person it was issued to. That is why bearer tokens (most JWTs are bearer tokens) must be stored carefully and kept short-lived: anyone who steals one can use it.

## Break-glass account

An emergency admin account kept aside for when the normal login system fails — for example, if the MFA service goes down. It usually has a very long, randomly generated password stored in a safe, and using it sets off alarms. It is a last resort, not a daily login.

## Brute-force attack

Trying every possible password (or code) until one works. Against a short PIN this is fast; against a long, random password it is not practical. Rate limiting and lockouts exist to make brute force too slow to be worth trying.

## Conditional access

Rules that decide whether a login is allowed based on conditions: where you are, what device you are on, how risky the sign-in looks. "Only allow admin logins from company laptops" is a conditional access rule. It is adaptive authentication enforced as policy.

## Credential stuffing

Taking usernames and passwords leaked from one breach and trying them on other sites, hoping people reused the same password. It works because reuse is common. It is not guessing — the passwords are real, they just belong to a different site.

## Device trust

The idea that a login from a known, managed device is safer than one from an unknown device. A company laptop with disk encryption and up-to-date software earns more trust than a random public computer. Device trust is often one of the signals used in adaptive authentication.

## Dictionary attack

A smarter version of brute force: instead of trying every possible string, the attacker tries words from a list — common passwords, names, dates, words from a dictionary, and passwords from past breaches. `Summer2025!` fails to a dictionary attack even though it looks complicated, because it follows a pattern the lists already contain.

## Enrolment

The process of setting a user up with an authentication method for the first time: registering a fingerprint, linking an authenticator app, issuing a security key. Enrolment is a weak point — if an attacker can enrol *their* device on *your* account, they own it. That is why enrolment usually needs a separate, verified step (like an in-person check or a code sent to an already-trusted channel).

## FIDO2

An open standard for passwordless and second-factor authentication, built by the FIDO Alliance. It lets a hardware key or a phone prove who you are using public-key cryptography, without a shared secret travelling over the network. FIDO2 is the standard behind security keys and passkeys.

## Identity provider (IdP)

A service that handles logins on behalf of other apps — for example, "Sign in with Google" or a company's Microsoft Entra ID. The app trusts the IdP to check who you are, and the IdP sends the app a signed statement (a token) saying so. One login, many apps — which is convenient, and also means the IdP becomes a very valuable target.

## Number matching

A defence against MFA fatigue. Instead of just tapping "Approve", the user has to type the two-digit number shown on the login screen into their phone. An attacker flooding approvals cannot pass this, because they do not know the number — and the user can see the number does not match anything they started.

## OAuth 2.0

A standard that lets one app act on your behalf in another app without sharing your password — for example, letting a calendar app read your email. It issues scoped tokens ("this app may read, but not send"). OAuth is about *authorisation* (what an app may do), not authentication, though it is often used next to OpenID Connect, which adds the "who are you" part.

## OpenID Connect (OIDC)

A layer on top of OAuth 2.0 that adds authentication. It lets an app ask an identity provider "who is this user?" and get back a signed answer (an ID token). "Sign in with Google" is usually OIDC underneath.

## Passkey

A FIDO2 credential stored on your phone or computer that replaces the password. You unlock it with your fingerprint or face, and it signs a challenge that only the real site can check. There is nothing to type, nothing to phish, and nothing to reuse — the same passkey cannot be used on a fake site, because the signature is tied to the real domain.

## Passwordless authentication

Any login that does not use a password: a passkey, a magic link sent by email, a code sent to your phone. The point is to remove the weakest factor entirely, instead of just adding a second one on top of it.

## Phishing kit

A ready-made package sold or shared by attackers that builds a convincing fake login page in minutes — including the real-time relay needed for adversary-in-the-middle attacks. Phishing is no longer a craft project; it is a product. That is why "train users not to click" is not enough on its own.

## Rate limiting

Slowing down or blocking repeated login attempts from the same source — for example, only allowing 5 tries per minute. It makes brute-force and credential-stuffing attacks too slow to be practical, while real users rarely notice it.

## Recovery codes

One-time codes given to you when you set up MFA, to use if you lose your second factor (your phone breaks, your key is lost). They should be printed or stored somewhere safe, and each one works once. An account with no recovery option is an account that can be lost forever — or one that gets recovered through a help-desk process an attacker can abuse.

## Replay attack

Capturing a valid authentication message (a code, a token, a signed response) and sending it again later to get in. Good systems stop this with short expiry times, one-time use, and a challenge that changes every time, so a captured message is useless a minute later.

## Risk-based authentication

Another name for adaptive authentication: the system scores how risky a login looks (new device, unusual location, odd hour, known breached password) and asks for more proof when the risk is high. Same idea, different label.

## SAML

An older standard (Security Assertion Markup Language) for single sign-on, common in large enterprises. Like OIDC, it lets an identity provider vouch for a user to an app. You will meet it in enterprise setups, even though newer apps tend to use OIDC.

## Session fixation

An attack where the attacker sets your session ID *before* you log in — for example, by sending you a link with a session ID in it. If the system does not give you a fresh session ID after login, the attacker already knows the ID of your logged-in session. The fix is simple: always issue a new session ID when someone logs in.

## Single sign-on (SSO)

Logging in once and getting into many apps without logging in again — the "Sign in with Google" pattern. Convenient, and it means one strong login protects many apps. The trade-off: if the SSO login is compromised, the attacker gets all of those apps at once, so SSO accounts need the strongest MFA you have.

## Step-up authentication

Asking for extra proof only when the user tries to do something sensitive — like changing a password, adding a payee, or viewing medical records — even though they are already logged in. It is adaptive authentication applied to *actions*, not just logins.

## Token binding

Tying a token to a specific device or connection, so a stolen token cannot be used from anywhere else. If the token is presented from a different device, it is rejected. It is a defence against token theft, but it is fiddly to implement, which is why most systems rely on short lifetimes instead.

## Vishing

Voice phishing — a phone call pretending to be IT support, your bank, or a colleague, trying to get you to hand over a password or an MFA code. It works because people trust a human voice more than an email. The defence is the same as for phishing: never read out a code to someone who called you.

## WebAuthn

The web standard (part of FIDO2) that lets browsers talk to authenticators — security keys, phone biometrics, built-in platform authenticators. When a site offers "sign in with a security key" or "create a passkey", WebAuthn is doing the work underneath.

## Zero trust

The principle that nothing is trusted just because it is inside the company network — every user, device, and request has to prove itself, every time. It is the opposite of the old idea that the office network is a safe castle and everything inside it can be trusted. Strong, phishing-resistant authentication is one of the main building blocks of zero trust.
