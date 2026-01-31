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