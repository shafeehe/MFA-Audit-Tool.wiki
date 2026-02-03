[text](url)> Security question it answers:

_“Do any IAM access keys violate rotation best practices?”_

This is not about how long secrets have existed, not about its rotation since created.
This functionality **ensures the key rotation hygiene**.

-----------------------------------------

## ✅Get-AccessKeyAgeReport : Detects the IAM User Access Keys that violate AWS key rotation policy. 


AWS recommends rotating access keys regularly (e.g., every 90 days) to minimize impact if they are compromised. Since AWS IAM access keys must be managed manually because AWS does not provide a native "auto-rotate" button for them, a need for auditing key rotational hygiene will help us better enforce the security best practices.

This functionality maintains the access key rotation hygiene by detecting the access keys that violate the Key Rotation Policies.
It tells us how long since the key was rotated. 

This function fetches data from AWS using the IAM Credential Report.

My initial plan was to get the creation date of the access keys but later i understood that AWS does not give the creation date but only the last rotated date. Also AWS Security Guidance is now rotation based, rather than creation based.
______________________________________________________________________________________________

NEXT TO DO AFTER UPL 25/01/26(Sunday):

- 1. Build script for Root Account security Check
- 2. Add the additional features (B. and C.) to GET-AccessKeyAgeReport
- 3. ensure GaurdRail and HELP documentation are added to all 4 features
- 4. Implement reporting function
- 5. A overall security report maybe an HTML Report
- 6. Package it into .nupkg and convert to an professionaly installable audit tool
- 7. Explore the possiblities of expanding from audit to include small security actionS?
_______________________________________________________________________________________________

PROGRESS UPDATE of 3rd feature (Get-AccessKeyAgeReport)
--------------------------------------------------------

I came to notice the output (returning objects) has become unreadable as it return many objects per each user. This will affect the output readability at scale. Hence Don’t report everything & Report only risks (or give a summary).

Rewriting the function cleanly from scratch with: 
✅ Key rotation age check (existing)
✅ Multiple active keys (B)
✅ Console + keys (C)
✅ Never-used keys (D)
✅ Only risky output (professional behavior)
✅ Clean findings + risk escalation

<img width="914" height="569" alt="image" src="https://github.com/user-attachments/assets/cfd10540-ffa8-427a-9c51-821a5484f764" />

---

