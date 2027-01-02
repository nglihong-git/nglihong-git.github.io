# nglihong-git.github.io: GitHub Pages Hub and NG Hub Infrastructure

Navigation hub for the owner GitHub Pages tools and project sites, and the
public key hosting and OAuth callback site for **NG Hub**, a personal,
single-user [Tesla Fleet API](https://developer.tesla.com) application.

- **Owner / user:** the repository owner only. The application is used with
  the owner's own Tesla vehicle and Tesla account.
- **Commercial use:** none. This is a personal, non-commercial project.
  No third-party users, no data sharing, resale, or advertising.

## Why this repository exists

Tesla requires every Fleet API application to publish a public key on a
domain the developer controls, at a fixed path, so Tesla can verify the
application before it may send vehicle commands. This site is that domain:

| Path | Purpose |
| --- | --- |
| `/.well-known/appspecific/com.tesla.3p.public-key.pem` | The application's EC public key (P-256), served verbatim for Tesla's verification. |
| `/callback.html` | OAuth redirect target for the Tesla authorization flow; displays the returned authorization code so the owner can complete sign-in. |
| `/index.html` | Navigation hub for present and future GitHub Pages tools and project sites. |
| `/nuvio/index.html` | Nuvio Account Manager v2.14.0, browser tool for Nuvio profiles, addons, plugins, collections, and home rows through the Nuvio API. |
| `/tesla-automation/` | Tesla Automation, Explained v1.1.0, plain-language feature guide, refreshed 2026-12-30. |
| `/agent-operator/` | The Agent Operator v1.1.0, anonymized AI agent practice profile and scorecard kit, refreshed 2026-12-30. |
| `/skills/` | Skills Library, 26 custom skills published anonymized as `skills/<skill>/SKILL.md` with CHANGELOG.md, refreshed 2027-01-01. Latest published sync: live_automation_anchors v1.0.0 and money_math_verification v1.0.0. Master library 30 skills, 4 not published here yet. |
| `/.nojekyll` | Empty marker so GitHub Pages serves the `.well-known` folder instead of ignoring dot-folders (Jekyll default). |

## Site architecture

- The root homepage is a directory for present and future GitHub Pages tools and project sites.
- Standalone tools should live in their own repositories and project Pages sites whenever possible, with the root hub linking to them.
- The Tesla NG Hub paths are reserved root infrastructure. Tesla registered this exact domain and fixed public key path, so the key, callback, and `.nojekyll` marker stay in this repository.

## Security notes

- Only the **public** key is published here — that is its purpose. The
  matching private key is **not** in this repository, has never been
  committed, and is stored locally by the owner with restricted file
  permissions. Command signing happens locally, never from this site.
- This site is fully static: it collects, stores, and transmits no data.
  The callback page reads the authorization code from the URL in the
  visitor's own browser only.
- If the key pair is ever rotated, the PEM file above is replaced and the
  change is recorded in the changelog below with its verification result.

## Verification

To confirm the published key is live and intact:

```sh
curl -s https://nglihong-git.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem
```

Expected: HTTP 200 and a PEM block beginning `-----BEGIN PUBLIC KEY-----`,
identical to the public key registered with the NG Hub application.

## Latest refresh

- **2027-01-01 nightly**: Master library still **30 skills**, **26 published anonymized** here, 4 not published here yet (built_thing_delivery_check, custom-connector-factory, email_filter_compaction, ios-shortcuts-builder). New tags today: built_thing_delivery_check **v1.1.0** (inventory every API data source, recheck the latest permission decision before a sharing fix lands, hub consolidation parity before retiring old spaces, inline SVG flags never flag emoji, compile every claimed platform, local only, not published here), live_automation_anchors **v1.0.0** (prove arrival lead time not just radius, backup health verified, late fire judged by audit record) and money_math_verification **v1.0.0** (state excluded fees, taxes, and activation with an estimated all-in total before any price verdict), both synced anonymized here, secret and personal scan clean. Tesla forks pushed over SSH today: tesla-rootssh merge **0be4a53** with tags v1.1.14-en.1 to .3, plus new public English edition repos Tesla-USB-Root and Tesla-CMD, linked from the front page. Nuvio **v2.14.0**, Tesla Automation guide **v1.1.0**, Agent Operator **v1.1.0** verified current. Tesla key, callback, and `.nojekyll` untouched.
- **2026-12-31 nightly**: Master library now **30 skills**, **26 published anonymized** here, 4 not published here yet (built_thing_delivery_check, custom-connector-factory, email_filter_compaction, ios-shortcuts-builder). New local skills: email_filter_compaction **v1.0.0** and ios-shortcuts-builder **v1.0.4** (nested repo, own history). First tags: built_thing_delivery_check **v1.0.0** (press every control, prove native end state, phone to television viewport check, full library check before a space build) and connector_credential_recovery **v1.0.0**, synced anonymized here, secret and personal scan clean. New public forks: tesla-rootssh and allplay-tesla, English editions for native CarPlay research, linked from the front page. Nuvio **v2.14.0**, Tesla Automation guide **v1.1.0**, Agent Operator **v1.1.0** verified current. Tesla key, callback, and `.nojekyll` untouched.
- **2026-12-30 nightly**: Skills Library now **26 published anonymized** here, master library **28 skills** with 2 not published here yet. Added cybersecurity-expert **v1.0.3**, synced nuviofy-glassio **v1.21.0** and uscis-case-checks **v1.2.0** anonymized copies, secret and personal scan clean. Landed locally today: custom-connector-factory **v1.1.0** and Lidl CLI **v0.3.1**, not published here. Nuvio **v2.14.0**, Tesla Automation guide **v1.1.0**, Agent Operator **v1.1.0** verified current. Tesla key, callback, and `.nojekyll` untouched.
- **2026-12-30**: Whole repo refresh. Agent Operator **v1.1.0** and Tesla Automation guide **v1.1.0** updated with the MCP relationship rule, nightly delta commits, 25-skill library, connector bridge tiers, platform request digest, persisted space UI state, and trunk guard plus seasonal charge limits. Nuvio **v2.14.0** verified current. Tesla key, callback, and `.nojekyll` untouched.
- **2026-12-30**: Front door refresh. Nuvio Account Manager at **v2.14.0** (generic collection cover editor, exact shared home reorder, production generic only). Skills Library space live and all 25 skills published anonymized in `skills/<skill>/SKILL.md` with CHANGELOG.md: viewable, editable, exportable, shareable SKILL.md links, one canonical place, no mirrors, secret and personal scan clean. Nightly VCS delta commit skill v1.1.0 refreshes this README and front page daily or on delta changes. MCP relationship rule: organized, knowledge recorded, keep improving, never repeat same mistakes, never waste each other's time or resources.

## Changelog

- **2026-11-08**: Root homepage converted into a GitHub Pages navigation hub for present and future tools and project sites. Tesla public key, OAuth callback, and `.nojekyll` were not changed. Verified live after the change: root hub HTTP 200 with the updated Nuvio Account Manager entry, public key HTTP 200 and byte-identical to the prior served key, callback HTTP 200 and byte-identical, and `/nuvio/` HTTP 200. Commits: `6c9c521de2fcd9c8f4e0b08a4d386dbc277f3aba` and `f2610deda66170210d5b597d062278601ddc8cce`.
- **2026-10-20** — Repository created and site published. Public key
  generated (EC prime256v1 / P-256), committed at the required
  `.well-known` path, and verified live: HTTP 200, served PEM byte-identical
  to the owner's local public key. Homepage and callback page verified
  HTTP 200. Origin and Redirect values for the Tesla developer application
  "NG Hub" designated as `https://nglihong-git.github.io` and
  `https://nglihong-git.github.io/callback.html` (form entry in progress).

## Related documentation

The full build log for the NG Hub application — application registration
drafts with verified character counts, key generation details, and
step-by-step verification results — is maintained by the owner alongside
the private half of this setup and is not published, by design.
