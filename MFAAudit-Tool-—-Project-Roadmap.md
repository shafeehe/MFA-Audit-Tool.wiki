🧭 Project Vision

Build a practical, security-aware AWS IAM auditing tool using PowerShell — starting simple, then evolving into a professional, modular, and automation-ready DevOps tool.

✅ Phase 1 — Learning & Foundation (Completed)

Goals

Understand AWS IAM basics, MFA, and access key hygiene

Learn PowerShell scripting fundamentals

Build first working automation script

Completed Milestones

✔ Installed AWS.Tools modules in PowerShell

✔ Successfully retrieved IAM users and MFA device data

✔ Wrote first script to check MFA status for all users

✔ Converted script into a reusable PowerShell function

✔ Learned module loading, autoloading, and session behavior

✔ Exported results using pipes (Format-Table / Export-Csv)

Key Outcomes

Gained confidence in PowerShell automation

Understood how AWS CLI credentials behave

Built the project’s first meaningful capability

🚀 Phase 2 — Turning Script into a Real Tool (Completed / In Progress)

Goals

Move from “script” → modular, reusable PowerShell tool

Learn Git & GitHub workflows

Introduce safety & professionalism into code

Completed Milestones

✔ Created MFAAudit PowerShell module structure

✔ Added Get-MFAReport as an exported cmdlet

✔ Implemented GuardRail account confirmation

✔ Learned:

Remove-Module vs Import-Module behavior

Autoloading and session reloads

Git add → commit → push workflow

Handling pull conflicts and rebasing

✔ Recovered deleted README and restored project history

✔ Published code to GitHub for version control

Key Outcomes

Project now exists as a legit module, not just a script

Learned real DevOps development workflow

Gained practical Git conflict-resolution experience

🛠 Phase 3 — Feature Enhancements (Planned / Upcoming)

Near-term roadmap

⏳ Add parameter support

-OnlyDisabled

-ExportCsv

-Profile <name>

⏳ Add Access Key Age Audit (90-day rotation check)

⏳ Inactive IAM Users Report Find users with no console / key activity > 90 days

⏳ Credential Report Integration (Pull IAM credential report automatically)
 Identify: passwords never used keys inactive users without MFA password policy gaps

⏳Add module versioning + changelog

⏳Export Full Security Audit Report

Stretch goals

⏳ Add HTML or Markdown report generator

⏳ Add summary statistics (totals, % MFA enabled)

⏳ Add multi-account selection & safe profile switching

🛡 Phase 4 — Security-Aware Improvements (Future)

Planned Enhancements

⏳ Detect static IAM access keys

⏳ Warn if running with full Admin privileges

⏳ Recommend SecurityAudit-role usage

⏳ Add optional STS session validation

⏳ Add audit logging output

Long-term goal
Transform tool toward a lightweight IAM security audit assistant.

🌍 Phase 5 — Cross-Platform & Packaging (Future)

Roadmap Items

⏳ Test module in PowerShell 7 (Linux & macOS)

⏳ Add installation instructions:

Manual install

Git-based install

⏳ Create tagged releases

⏳ Publish as installable package (future option)

🧠 Learning & Growth Highlights

This project has strengthened skills in:

PowerShell scripting & automation

AWS IAM & credential behavior

Git & version-control discipline

Debugging & conflict-resolution in Git

Professional tooling mindset

DevOps engineering habits

This is not just a tool, rather a hands-on journey of capability building.

🎯 Project Philosophy

Start simple

Improve in iterations

Keep safety first

Build understanding, not shortcuts

Treat every mistake as a learning milestone
