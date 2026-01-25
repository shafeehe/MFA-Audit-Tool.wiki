> Security question it answers:

_“Do any IAM access keys violate rotation best practices?”_

This is not about how long secrets have existed, not about its rotation since created.
This functionality **ensures the key rotation hygiene**.

-----------------------------------------

## ✅Get-AccessKeyAgeReport

This functionality maintains the access key rotation hygiene by detecting the access keys that violate the Key Rotation Policies.
It tells us how long since the key was rotated.

My initial plan was to get the creation date of the access keys but later i understood that AWS does not give the creation date but only the last rotated date. Also AWS Security Guidance is now rotation based, rather than creation based.