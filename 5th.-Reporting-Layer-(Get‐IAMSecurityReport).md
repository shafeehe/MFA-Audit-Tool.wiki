###  🧠 Important Concept
- Security layer = detection
- Reporting layer = presentation
- You’ve finished '**detection**', Now we design '**presentation**'.
----------------------------

Architecture
---
### 1. Call all audit functions:

- The Reporting Cmdlet should include all 4 functionalities of Security Layer :
   -  $mfa = Get-MFAReport | $inactive = Get-InactiveIAMUsers | $keys = Get-AccessKeyAgeReport | $root = Get-RootAccountSecurity .

### 2. Combine the results: 

- Flatten the outputs into a unified collection
<img width="923" height="101" alt="image" src="https://github.com/user-attachments/assets/e97a6531-f8ac-4a04-adf0-164bec87eb4a" />

### 3. Export the report:

<img width="197" height="139" alt="image" src="https://github.com/user-attachments/assets/b78906c4-cbc8-40e8-8f6b-7836d94dbba3" />      
<img width="198" height="93" alt="image" src="https://github.com/user-attachments/assets/28d8620e-7c9c-4647-a4a7-b0f315128130" />

___________________________________________________

<img width="692" height="446" alt="image" src="https://github.com/user-attachments/assets/9f700998-7c24-4e38-9dd9-b86b9738f8f8" />

___________________________________________________



