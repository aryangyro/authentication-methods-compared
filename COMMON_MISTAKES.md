# Common Mistakes When Choosing an Authentication Method

Mistakes I kept running into while comparing passwords, tokens and MFA
— and what each one actually costs in a real system. Every example
below is a real failure pattern, not a made-up one.

## 1. Treating MFA as a fix for a bad password policy

Turning on MFA and then letting users keep `Summer2024!` as their
password feels like progress, but the password is still the first
factor, and it is still guessable, reusable and phishable. MFA limits
the damage when a password leaks; it does not make a weak password
strong. Fix the password rules (length, no reuse, breach checking)
first, then add the second factor on top of a password that is worth
protecting.

## 2. Using SMS codes and calling it phishing-resistant

An SMS code proves the attacker does not have your phone — unless they
SIM-swapped you, intercepted the message, or just phoned you and asked
you to read the code out loud, which is exactly what real phishing
calls do. SMS-based MFA stops casual credential stuffing, but it is not
phishing-resistant. If the threat you care about is phishing, you need
FIDO2 or passkeys, where the credential is bound to the real site and
simply will not work on a fake one. Picking the method without naming
the threat first is how teams end up with the wrong kind of MFA.

## 3. Issuing tokens that never expire

A token that lives forever is a password that lives forever, just with
a different name. The write-up shows token-based authentication working
well — but only because the tokens have short lifetimes and refresh
tokens that can be revoked. I have seen demo code (and real code) hand
out a JWT with no expiry "to keep things simple". If that token leaks,
the attacker is logged in until someone notices and rotates the
signing key. Short-lived access tokens plus revocable refresh tokens is
not extra complexity for its own sake; it is the whole point.

## 4. Comparing methods by strength alone, ignoring recovery

Every comparison table ranks methods by how hard they are to break.
Almost none of them rank methods by what happens when a user loses
access — a lost phone, a broken security key, a forgotten password.
Recovery is where real systems actually fail: the reset flow becomes
the weakest link, usually a "click this link in your email" that
bypasses the MFA you just deployed. When you choose a method, ask what
the recovery path looks like, and assume attackers will find it first.

## 5. Letting users pick "remember this device" forever

"Trust this device for 30 days" is a reasonable convenience. "Trust
this device" with no expiry, stored in a cookie that never rotates, is
a second factor that silently stops existing. A stolen laptop or a
shared computer then skips MFA entirely, and nobody notices because
the login still "works". Device trust needs an expiry, a way to revoke
it, and a list the user can actually see. If your users cannot see
which devices are trusted, neither can you.

## 6. Rolling out MFA without a plan for the exceptions

Every rollout has edge cases: the executive who travels without a
phone signal, the service account that cannot do a second factor, the
shared kiosk in a ward. If there is no approved exception process,
people invent their own — usually by sharing one account, or by getting
IT to quietly disable MFA "just for this user". Undocumented exceptions
are worse than no MFA at all, because now you believe you are protected
and you are not. Plan the exceptions before the rollout, write them
down, review them regularly, and expire them.

## 7. Measuring success by enrolment, not by attacks blocked

"We got 95% of users enrolled in MFA" is a nice number for a slide. It
says nothing about whether phishing logins actually dropped, whether
anyone bypassed the check, or whether the remaining 5% includes the
admin accounts that matter most. Enrolment is an input. Measure the
output: failed phishing attempts, account-takeover reports, helpdesk
calls about lockouts. If the number you report would look just as good
with MFA half-broken, it is the wrong number.
