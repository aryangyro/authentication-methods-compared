# Troubleshooting: When Authentication Goes Wrong

Authentication problems are the most common support tickets in any
system, and most of them are not attacks — they are ordinary users
locked out of their own accounts. This file collects the problems
that come up again and again, what usually causes them, and what to
check first. The fixes are written for the person running the
system, not the person locked out of it.

---

## 1. "I typed the right password and it still says wrong"

**Check first:** is Caps Lock on, and is the keyboard layout the
one the user thinks it is? A password set on a different layout
will never match. This sounds too simple to be the cause, and it
is the cause more often than anyone admits.

**Next:** look at how the password is stored. If the system compares
with `==` on a plain string instead of a constant-time hash check,
a timing difference can leak information — but a straight "wrong
password" usually means the stored hash and the typed password
genuinely do not match. That points at the reset flow: did the user
reset the password and then try the old one, or did the reset email
go to an address they no longer use?

**The deeper lesson:** a password that is "right" in the user's
head and wrong in the database is a data problem, not a user
problem. Check the stored value's history before blaming the user.

---

## 2. Account locked after a few wrong tries

**What is happening:** the lockout is working as designed. The
question is whether it is designed well. A lockout that triggers
after three tries and lasts an hour will lock out real users who
mistype, and it gives an attacker a free denial-of-service tool:
try three wrong passwords against your target's account and they
cannot log in at all.

**What to check:**

- Does the lockout count attempts per account, or per IP address?
  Per-account lockouts are the ones attackers abuse.
- Is there a progressive delay instead of a hard lock? A short
  delay that grows with each failure stops guessing without
  locking anyone out.
- Is there a working unlock path that does not depend on the same
  password? If the only way back in is a password reset email,
  make sure that email actually arrives (see problem 4).

**The fix:** prefer rate limiting and growing delays over hard
lockouts. If you must lock accounts, lock them briefly and log
every lockout so you can tell a brute-force attempt from a user
having a bad morning.

---

## 3. The MFA code never works

**Check the clock first.** Time-based codes (TOTP) are generated
from the current time, split into 30-second windows. If the user's
phone clock is off by more than a minute, every code they type will
be rejected even though their authenticator app is fine. This is
the single most common cause, and the fix is to turn on automatic
time on the phone.

**Check the secret.** If the code fails for every user, the shared
secret was probably stored or copied wrong when the account was
enrolled. Re-enrol the user and watch the first code work before
closing the ticket.

**Check the window.** A server that only accepts the current
30-second window will reject codes typed at the boundary. Accepting
one window either side of the current one is standard practice and
stops most "it worked a second ago" complaints.

**The deeper lesson:** when MFA fails, users reach for the recovery
codes. If those were never printed or saved, the account is
unrecoverable by design. Enrolment is the moment to make sure the
user actually has their recovery codes — not the moment they are
locked out.

---

## 4. The password reset email never arrives

**Check first:** the spam folder, and whether the reset email is
being sent from an address the user's mail provider trusts. A
reset email that lands in spam is, from the user's point of view,
a reset email that was never sent.

**Check the address.** Users forget which email they registered
with, especially if they have a work address and a personal one.
If the system says "if an account exists, we sent an email" (which
it should, to avoid confirming which addresses have accounts),
there is no way for the user to tell whether the email went to the
wrong address or nowhere at all. That ambiguity is a security
feature, but it makes debugging harder — check the mail logs on
the server side.

**Check expiry.** Most reset links expire after an hour or so. A
user who clicks a link from yesterday's email will get an error
that looks like the reset is broken. The fix is a clear message:
"this link has expired, request a new one" — not a generic error.

---

## 5. "I logged in, but it keeps asking me to log in again"

**What is happening:** the session is not surviving. Either the
session token is expiring too fast, or it is being lost between
requests.

**What to check:**

- Is the session cookie being set with the right domain and path?
  A cookie set for `app.example.com` will not be sent to
  `www.example.com`.
- Is the cookie marked Secure but the site served over plain HTTP
  in testing? The browser will simply not send it.
- Is the token's expiry shorter than the user expects? A token
  that lives for 15 minutes with no refresh mechanism means a
  user filling in a long form gets logged out halfway through.
- Is the server storing sessions in memory and restarting often?
  Every restart logs everyone out.

**The fix:** use a refresh token with a longer life alongside a
short-lived access token, and store sessions somewhere that
survives a restart. And revoke the refresh token when the user
changes their password — otherwise a stolen session survives the
reset that was supposed to kill it.

---

## 6. "It worked yesterday" — the token that silently expired

Token-based login fails in a specific, confusing way: everything
works until the token expires, and then every request fails at
once with an error that says nothing useful. The user did nothing
wrong. The token simply ran out.

**What to check:**

- Does the client handle a 401 by refreshing the token, or does
  it just show an error? A client that does not refresh is a
  client that logs users out for no visible reason.
- Is the token's expiry time in the token itself, and is the
  server's clock in sync with the client's? Clock skew between
  the token issuer and the service checking it produces exactly
  this symptom.
- Was the token revoked on the server — for example, after a
  password change or an admin action — while the client still
  thinks it is valid?

**The rule:** every token should have a clear lifetime, the client
should know what it is, and the error message should say "your
session expired, please log in again" instead of a bare 401.

---

## 7. SSO works for everyone except one person

Single sign-on failures that hit one user and nobody else are
almost always about that user's account in the identity provider,
not about your system.

**What to check:**

- Is the user's account actually in the right group? SSO grants
  access based on group membership, and a user who changed teams
  may have lost the group that grants access.
- Does the user's name or email in the identity provider match
  what your system expects? A name change after marriage, or a
  different spelling of the same name, breaks the match.
- Has the user's account been disabled or locked in the identity
  provider while still looking active in yours?

**The fix:** log the exact claim the identity provider sent, and
compare it with what your system expected. The answer is usually
visible in that one comparison.

---

## Quick checklist

Before escalating any authentication problem, check these five:

1. The clock — on the user's device and on the server.
2. The email — which address, spam folder, expiry of the link.
3. The lockout — is it the system locking the user out?
4. The token — expired, revoked, or lost between requests?
5. The group — is the user still in the group that grants access?

Most authentication tickets end at step one or two. The rest are
usually a mismatch between what the system recorded and what the
user remembers — and the logs will show you which one is right.
