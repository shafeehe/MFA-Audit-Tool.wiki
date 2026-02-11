-----------------------------------------

## ✅Access Key Security Audit (Get-AccessKeyAgeReport)

- Audits AWS IAM access key security posture and detects risky configurations such as access key rotation hygiene.

- Get-AccessKeyAgeReport analyzes AWS IAM credential report data to assess access key security posture across IAM users.

- The cmdlet consolidates multiple security checks into a single per-user risk assessment.

 -This feature focuses on **key rotation hygiene**, **key rotation compliance**, and **exposure risk reduction**.

Security Checks Performed
------------------------

- 1️⃣ Access Key Rotation Policy

   - Detects keys not rotated within the specified threshold (default: 90 days).
   - Risk Level: HIGH

- 2️⃣ Never-Used Access Keys

   - Identifies active keys that have never been used since creation.
   - Risk Level: MEDIUM

- 3️⃣ Multiple Active Access Keys

   - Flags users with more than one active access key.
   - AWS recommends maintaining only one active key per IAM user.
   - Risk Level: MEDIUM

- 4️⃣ Console Password + Active Access Keys

   - Identifies users with both console login enabled and active API credentials.
   - This increases the attack surface.
   - Risk Level: MEDIUM
_________________________________________________________________________________

- AWS recommends rotating access keys regularly (e.g., every 90 days) to minimize impact if they are compromised. Since AWS IAM access keys must be managed manually because AWS does not provide a native "auto-rotate" button for them, a need for auditing key rotational hygiene will help us better enforce the security best practices.

- This functionality maintains the access key rotation hygiene by detecting the access keys that violate the Key Rotation Policies.
It tells us how long since the key was rotated. 

- This function fetches data from AWS using the IAM Credential Report.

- My initial plan was to get the creation date of the access keys but later i understood that AWS does not give the creation date but only the last rotated date. Also AWS Security Guidance is now rotation based, rather than creation based.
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

I came to notice the output (returning objects) has become bulkier as it return many objects per each user. This will affect the output readability at scale. Hence Don’t report everything & Report only risks (or give a summary).

Rewriting the function cleanly from scratch with: 
✅ Key rotation age check (existing)
✅ Multiple active keys (B)
✅ Console + keys (C)
✅ Never-used keys (D)
✅ Only risky output (professional behavior)
✅ Clean findings + risk escalation
_______________________________________


<img width="914" height="569" alt="image" src="https://github.com/user-attachments/assets/cfd10540-ffa8-427a-9c51-821a5484f764" />

_______________________________________


<img width="883" height="298" alt="image" src="https://github.com/user-attachments/assets/e02ba251-e02a-401f-b90c-686a92bea6cd" />

________________________________________

<img width="1083" height="566" alt="image" src="https://github.com/user-attachments/assets/dd8f024e-cf50-42e8-b1a7-c7a6ef45b982" />
________________________________________

<img width="1083" height="566" alt="image" src="https://github.com/user-attachments/assets/924426b8-be28-4599-817e-ec91d1782228" />

________________________________________

### Design Philosophy

- Per-user consolidated audit
- Risk-based classification
- Automation-compatible structured objects
- No hardcoded formatting
- Supports enterprise-scale IAM environments

____________________




