> ## 📌 Overview

- The root account has unrestricted access to an AWS account and should be used only for account-level setup.
This audit evaluates the security posture of the root account and flags critical misconfigurations.
______________________________________________

* ###  **✅Cmdlet: Get-RootAccountSecurity**

Audits the AWS Root Account for critical security risks using the IAM-Credentials-Report

### Checks performed:

* Root MFA status
* Presence of active root access keys
* Recent root console login activity
* Overall root account risk classification

### Risk levels returned:

* LOW – No security issues detected
* HIGH – Risky root usage detected (e.g., recent console login)
* CRITICAL – Severe misconfiguration (e.g., MFA disabled or active access keys)