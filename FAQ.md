# Authentication FAQ

## Is a long password enough on its own?

A long, unique passphrase is strong against guessing, but it does
nothing against phishing: if a user types it into a fake login page,
the attacker has it. That is why a second factor matters even with
good passwords.

## Are SMS codes good MFA?

Better than no second factor, but the weakest common option. Codes can
be intercepted through SIM swaps or read by malware on the phone. An
authenticator app is stronger, and a hardware security key or passkey
is stronger still because it will not work on a look-alike site.

## What is the difference between a session token and a password?

A password proves who you are at login time. A session token is a
temporary pass issued after that proof, so you do not resend the
password on every request. Tokens should expire, be revocable, and be
treated like passwords while they are valid.

## Why do sites keep asking me to log in again for sensitive actions?

Because a stolen session token would otherwise allow everything.
Re-checking the password or second factor before changing an email,
password, or payment method limits what a hijacked session can do.

## What should I do if a service only offers passwords?

Use a unique passphrase from a password manager, turn on any login
alerts the service offers, and keep the recovery email account itself
protected with MFA, since password resets usually go there.
