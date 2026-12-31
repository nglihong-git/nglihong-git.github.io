# Changelog

## 1.0.3 2026-12-30
Android Google sign-in fingerprint confirmed by user as his automation, logged as expected pattern with once-per-new-fingerprint confirmation rule.

## 1.0.2 2026-12-30
Accounts and MFA audit lessons: audit the code-delivery chain, email-delivered codes collapse MFA to one factor for money and identity accounts, triage sign-in alerts against automation fingerprints, vault metadata cannot prove MFA status, unconnected mailboxes are blind spots.

## 1.0.1 2026-12-30
First live audit lessons. Audit helper skips venv, vendor, site-packages, tools, cache, dist, build, target trees and benign names cacert.pem and secrets.py after false positives and whole-workspace timeouts. Playbook now scopes scans to code and config trees. Audit itself: skills and connectors clean, keys and sessions 600, localhost-only listeners, one state dir tightened 2755 to 2770.

## 1.0.0 2026-12-30
Initial skill. Defensive expert coverage: threat modeling, identity and account hardening, phishing and scam verification, devices and home network, secure code and automation review, cloud and API security, vulnerability management, incident response, privacy, and AI agent prompt-injection defense. Learning loop: every task feeds references/LESSONS.md, durable rules fold into SKILL.md or PLAYBOOKS.md, changelog plus local git commit plus annotated semver tag cybersecurity-expert/vX.Y.Z in the master skills repo, anonymize and rescan before publishing.
