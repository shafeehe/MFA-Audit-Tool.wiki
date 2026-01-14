Today I refactored my PowerShell IAM audit cmdlet from a display-only script into a **fully automation-compatible tool** by introducing boolean-based logic, clean object output, and explicit switch-driven behavior.


### 1️⃣ I moved from “script output” to automation-compatible objects

Originally, my script:
returned strings like "Active" / "Inactive"
looked fine on screen, but was fragile for automation

**Automation depends on truth values (booleans), not text.**

So I introduced a boolean property (Inactive = $true / $false)
kept human-readable text (Status) only for display
👉 This made my cmdlet machine-safe and future-proof.


### 3️⃣ **I made my cmdlet intentionally extensible using switches**




You added switches like:
-OnlyInactive
-IncludeSummary

This means:
default behavior is clean and predictable
extra output is explicitly requested
no surprises in pipelines
👉 This is how professional cmdlets are designed.


I separated machine-readable data from human-readable presentation, handled PowerShell’s formatting model correctly, and implemented optional summary output without breaking pipeline compatibility. This established a solid foundation for scalable security audits and future feature expansion.

----------------------------------------------------------------------------------------------

## Moving onto an Audit Framework that combines **security** and **reporting**:

That means:

<img width="694" height="220" alt="image" src="https://github.com/user-attachments/assets/ee9f42b5-1ecd-461a-99ef-d6d263338cc4" />

* -Multiple security checks
* -Consistent output model
* -Unified reporting layer

You’re now at the framework boundary.
-----------------------------------------------------------------------------------------------

<html>
<body>
<!--StartFragment--><h2 data-start="931" data-end="986">Combined roadmap (Security + Reporting together)</h2>
<h3 data-start="988" data-end="1034">🔹 Phase 3A — Security checks (data layer)</h3>
**Anything that queries AWS and evaluates risk = Security layer</p>**
**<p> Presenting the results of those security checks in a consumable form = Reporting layer</p>**
<p data-start="1036" data-end="1095">You will add <strong data-start="1049" data-end="1064">new cmdlets</strong>, each returning clean objects.</p>
<p data-start="1097" data-end="1133"><strong data-start="1097" data-end="1133">Each cmdlet does ONE thing well.</strong></p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Cmdlet | Purpose
-- | --
Get-MFAReport | MFA status per IAM user
Get-InactiveIAMUsers | Activity-based audit (done)
Get-AccessKeyAgeReport | Keys older than N days
Get-RootAccountSecurity | Root MFA, keys, usage

</div></div>
<p data-start="1385" data-end="1398">All of these:</p>
<ul data-start="1399" data-end="1479">
<li data-start="1399" data-end="1419">
<p data-start="1401" data-end="1419">return <strong data-start="1408" data-end="1419">objects</strong></p>
</li>
<li data-start="1420" data-end="1450">
<p data-start="1422" data-end="1450">contain <strong data-start="1430" data-end="1450">booleans + dates</strong></p>
</li>
<li data-start="1451" data-end="1479">
<p data-start="1453" data-end="1479">no formatting logic inside</p></li></ul><!--EndFragment-->
</body>
</html>
-----------------------------------------------------------------------------------------

<html>
<body>
<!--StartFragment--><h3 data-start="1486" data-end="1534">🔹 Phase 3B — Reporting layer (presentation)</h3>
<p data-start="1536" data-end="1582">Once data is reliable, reporting becomes easy. The Security Check prints results — but printing does not make it reporting. <br>
Examples of Reporting: 
<img width="428" height="149" alt="image" src="https://github.com/user-attachments/assets/1b420a45-6895-484b-ba95-39a4c4edfb53" />

<p data-start="1762" data-end="1837"><strong data-start="1762" data-end="1776">Important:</strong><br data-start="1776" data-end="1779">
Reports <strong data-start="1787" data-end="1806">consume objects</strong>, they do not re-run AWS logic.</p>
<!--EndFragment-->
</body>
</html>

<img width="844" height="344" alt="image" src="https://github.com/user-attachments/assets/a49bb55a-3fdc-4a57-96ce-4fb3750b287e" />

***

<img width="788" height="768" alt="image" src="https://github.com/user-attachments/assets/a1443858-2c30-4b8c-9cd2-3fe048843cb3" />

-----------------

## Limitations of the 2nd Feature "Get-InactiveIAMUsers" :

Get-AccessKeyAgeReport can be used to detect security exposure risks, But IAM-Inactive Users Report only identifies usage-related risks.


<img width="789" height="704" alt="image" src="https://github.com/user-attachments/assets/36320571-3a0b-4fb3-b832-da480bdaa6e3" />


***
SOLUTION: Add the new feature "Get-AccessKeyAgeReport"

<img width="766" height="231" alt="image" src="https://github.com/user-attachments/assets/af5da020-7a56-4869-9850-51295e135b23" />

