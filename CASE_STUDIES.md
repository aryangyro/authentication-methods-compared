# Case Studies — Authentication Methods Compared

Three short, realistic stories about choosing an authentication method.
Each one names the situation, the choice that was made, what went wrong
(or right), and the lesson. None of them has a perfect answer — that is
the point. The comparison in the README explains the methods; these
stories show what the trade-offs feel like in practice.

## 1. The small hospital that rolled out MFA too fast

A 200-bed hospital had passwords only, and a phishing email got a nurse
to hand over her login. The attacker read patient records for three
days before anyone noticed. Management reacted by turning on MFA for
everyone, all at once, with an authenticator app and no exceptions.

The rollout nearly failed. Night-shift nurses shared a ward phone, so
several people could not complete the second factor on their own device.
A senior doctor locked himself out before a surgery list and had IT
disable MFA for his account "just for today" — and nobody re-enabled it
for six weeks. Helpdesk calls tripled for a month.

What saved it was slowing down: a two-week pilot on one ward, a printed
backup-code envelope kept in the ward safe for shared devices, and a
written rule that no one — including doctors — gets a permanent MFA
exception. A year later, phishing attempts still arrive, but none has
led to a login since.

**Lesson:** MFA is the right answer, but the rollout is part of the
security. An exception process with no expiry is just a hole with
paperwork. Pilot first, plan for shared devices, and treat "temporarily
disabled" as a finding, not a favour.

## 2. The online shop that stayed on passwords — and made it work

A shop with four staff and about 2,000 customers could not afford
hardware keys or a managed identity service. The owner decided to stay
with passwords, but to do them properly: a password manager for staff,
a minimum length of 14 characters, breached-password checking against
public lists, and lockout after five wrong attempts.

The weak point turned out not to be the passwords at all — it was
password reset. The reset link was emailed with no expiry, and a
customer whose inbox had been compromised lost their account that way.
The fix was cheap: reset links now expire after 30 minutes and can only
be used once.

Two years on, the shop has had no account takeover. The owner still
plans to add TOTP for staff logins when the budget allows, and knows the
customer accounts are the weaker side of the setup.

**Lesson:** the method you choose matters less than the method you
actually operate well. A well-run password system with expiry on reset
links beats a half-finished MFA rollout. But know where your weak side
is — here, it is customer reset, not staff login — and say it out loud.

## 3. The hobby project that picked passkeys first

A developer building a small community forum for about 300 users
decided to skip passwords entirely and use passkeys from day one. No
passwords to steal, no reset flow to attack, nothing to phish. On
paper, it was the strongest option in the README.

In practice, a third of the users were on old phones or shared computers
where passkeys did not work smoothly, and there was no fallback — if
your device did not support it, you simply could not join. The
developer added a fallback: email magic links, which are weaker than
passkeys but usable everywhere. Most users now sign in with a passkey
and never think about it; the few on old devices use the link.

**Lesson:** the strongest method is not the best method if a chunk of
your users cannot use it. A strong default with a weaker, well-understood
fallback beats a strong-only system that locks people out. The fallback
is part of the design — build it deliberately, with expiry and single
use, instead of bolting it on after complaints.
