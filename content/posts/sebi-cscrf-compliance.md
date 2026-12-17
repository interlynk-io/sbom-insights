+++
date = '2026-12-15T10:00:00+05:30'
draft = false
title = 'SBOM Compliance Series (Part 5): Understanding SEBI CSCRF, 🇮🇳 India Compliance'
categories = ['SBOM', 'Compliance', 'SEBI']
tags = ['SBOM', 'quality', 'scoring', 'compliance', 'sebi', 'cscrf', 'india', 'financial-sector']
author = 'Vivek Sahu'
description = 'Understand SEBI CSCRF SBOM compliance for India’s financial sector. Learn the 5 scored and 4 ignored fields, why they exist, and how to validate your SBOM using sbomqs.'
+++

## Overview

This is the fifth part of our SBOM compliance series. In the [previous post](https://sbom-insights.dev/posts/bsi-tr-03183-v2.0-compliance/), we discussed [**BSI TR-03183-2 v2.0**](https://sbom-insights.dev/posts/bsi-tr-03183-v2.0-compliance/), Germany's updated SBOM compliance framework. In this post, we will discuss **SEBI CSCRF**, the Cyber Security and Cyber Resilience Framework from India's Securities and Exchange Board — what it expects from an SBOM, how it differs from global frameworks, and how to check compliance. Let's go.

## Context

🇮🇳 India's **Securities and Exchange Board of India (SEBI)** published the **Cyber Security and Cyber Resilience Framework (CSCRF)** in 2024. It mandates that **regulated entities** to stock exchanges, clearing corporations, and depositories, maintain **Software Bill of Materials (SBOMs)** for their critical technology infrastructure.

SEBI's mandate is sector-specific and targeted. Unlike broad frameworks like NTIA (USA) or BSI (Germany) that apply to general software supply chains, SEBI CSCRF focuses on **financial market infrastructure**, the systems that power India's capital markets. A compromised dependency in a trading engine or settlement system can have systemic consequences. SEBI knows this, and SBOMs are its answer to transparency.

> **Why SBOMs for financial markets?** Because you cannot secure what you cannot see. SEBI CSCRF requires regulated entities to know exactly what software components run in their critical systems, who supplied them, under what license, and whether the dependency graph is complete.

## What makes SEBI CSCRF different?

SEBI CSCRF §4 lists **nine SBOM requirements**. But here is the thing, only **five** of them can be directly represented in standard SBOM formats (SPDX and CycloneDX). The remaining four describe **processes and operational attributes** that SBOM files simply do not carry.

This is an important distinction. SEBI is not asking for an exhaustive, hundred-field SBOM. It is asking for a **focused, implementation-ready** SBOM that covers the essentials of component identification, integrity, and transparency. And it is honest about what belongs in an SBOM versus what belongs in organizational policy.

Here is what sets SEBI apart:

- **Financial sector focus.** SEBI CSCRF applies only to stock exchanges, clearing corporations, and depositories. Not every software vendor in India. This makes the scope narrow but the stakes high.

- **Implementation over completeness.** SEBI does not demand the exhaustive field lists of BSI v2.1 or the process metadata of NTIA 2026. It asks for five concrete, actionable fields that tooling can actually generate and validate.

- **Process-aware honesty.** Four of SEBI's nine requirements (encryption used, update frequency, access control, error handling) are acknowledged as **operational procedures** that live outside the SBOM file itself. This is refreshingly pragmatic.

Now, let's walk through each field.

## SEBI CSCRF §4 Required Fields

SEBI CSCRF §4 defines nine requirements. `sbomqs` evaluates **five** that can be directly represented in SPDX and CycloneDX. The remaining four appear in the compliance report for awareness but do not affect the score.

### 1. License Information

Official definition (§4.a):
> "License information"

This is the most concise field definition in any compliance framework we have covered. SEBI simply says: tell us the license. Why? Because license compliance is a **precondition for operational risk management** in regulated environments. A component with an incompatible or unknown license can expose the organization to legal liability, which translates directly into financial and reputational risk.

SEBI does not mandate SPDX identifiers specifically, but `sbomqs` enforces them because they are the only machine-processable way to answer the question: "What license is this component under?"

Accepted values:

- Valid SPDX license identifier (e.g., `MIT`, `Apache-2.0`)
- SPDX license expression (e.g., `MIT OR Apache-2.0`)
- Proprietary or custom license with clear identification

**SBOM Mapping:**

- SPDX v2.3+:
  - `packages[].licenseConcluded` (preferred)
  - `packages[].licenseDeclared` (fallback)

- SPDX v3.0.1+:
  - `Relationship` with `relationshipType: hasConcludedLicense` → `simplelicensing_LicenseExpression` (primary)
  - `Relationship` with `relationshipType: hasDeclaredLicense` → `simplelicensing_LicenseExpression` (fallback)

- CycloneDX v1.4+:
  - `components[].licenses[].license.id` or `license.name`
  - `components[].licenses[].expression`

- CycloneDX v1.6+:
  - `components[].licenses[].license.acknowledgement`: "concluded" (primary) or "declared" (fallback)

### 2. Name of the Supplier

Official definition (§4.b):
> "Name of the supplier"

SEBI requires an identifiable supplier for every component. Not the originator. Not the manufacturer. The **supplier** — the entity that distributes the component to you. This matters in financial markets because supply chain attacks often happen at the distribution layer, not the authoring layer.

Accepted values:

- Organization name(e.g., Apache Software Foundation)
- Person name (for individual-maintained projects)
- Valid email address (as a machine-readable identifier)

> Placeholder values like `NOASSERTION`, `NONE`, or `Unknown` are **not** accepted.

**SBOM Mapping:**

- SPDX v2.3+:
  - `packages[].supplier`: `Person:` or `Organization:` with name or email

- SPDX v3.0.1+:
  - `software_Package.suppliedBy` → `Organization.name` / `Organization.externalIdentifiers` (email) or `Person.name` / `Person.externalIdentifiers` (email)

- CycloneDX v1.4+:
  - `components[].supplier.name`
  - `components[].supplier.contact.email`

### 3. All Primary Components with Transitive Dependencies and Relationships

Official definition (§4.c):
> "All primary (top level) components with all their transitive dependencies (including third-party dependencies whether in-house or open-source components) and relationships"

This is SEBI's dependency requirement, and it is **explicitly transitive**. It;s not just about direct dependencies nor just about top-level components. It's more about full dependency graph, including third-party, open-source, and in-house components.

`sbomqs` evaluates the **structural integrity** of this graph: whether dependencies are declared, all references resolve to actual components, and every component is reachable from the primary component. Orphaned components (those with no path from the primary) are flagged as gaps.

> **Important limitation:** `sbomqs` cannot verify if the producer discovered every real-world transitive dependency. That depends on the scanner used. A producer could declare 5 dependencies when the software actually has 50, and `sbomqs` would score the structural integrity of those 5 highly. Structural integrity is necessary but not sufficient for true exhaustive discovery.

**SBOM Mapping:**

- SPDX v2.3+:
  - `relationships[]` with `relationshipType: DEPENDS_ON`, `CONTAINS`, `DESCRIBES`

- SPDX v3.0.1+:
  - `Relationship` with `relationshipType: dependsOn`, `contains`, `describes`

- CycloneDX v1.4+:
  - `dependencies[]` graph with `ref` and `dependsOn[]`

### 4. Known Unknown (Incomplete Dependency Graph)

Official definition (§4.g):
> "Known unknown (where a SBOM does not include a full dependency graph)"

This is SEBI's most distinctive field which requires the producer to **explicitly declare when the dependency graph is incomplete**. This is about honesty or transparency, not structural correctness. The producer must acknowledge gaps rather than silently presenting a partial graph as exhaustive.

Accepted values:

- **Complete**: all dependencies enumerated
- **Incomplete**: partial graph acknowledged
- **Unknown**: no assertion made

> **Important limitation:** SPDX 2.3 does not provide a standard data field for completeness declarations. Therefore, `sbomqs` marks this field as **ignored for SPDX 2.3**. Organizations using SPDX 2.3 should upgrade to SPDX 3.0 or CycloneDX if they need to satisfy this SEBI requirement.

**SBOM Mapping:**

- SPDX v3.0.1+:
  - `Relationship.completeness`: `"complete"`, `"incomplete"`, or `"noAssertion"`

- CycloneDX v1.4+:
  - `compositions[].aggregate`: `"complete"`, `"incomplete"`, or `"unknown"`

- SPDX v2.3+:
  - **No native field.** Evaluation is ignored by sbomqs.

### 5. Cryptographic Hash of the Components

Official definition (§4.e):
> "Cryptographic hash of the components"

SEBI requires a cryptographic hash for integrity verification. Unlike BSI v2.1, which mandates SHA-512 specifically, SEBI does not prescribe an algorithm. `sbomqs` accepts SHA-256 and stronger, and flags MD5/SHA-1 as weak.

Accepted values:

- Strong: `SHA-256`, `SHA-384`, `SHA-512`, `SHA3-256`, etc.
- Weak (accepted but flagged): `MD5`, `SHA-1`

**SBOM Mapping:**

- SPDX v2.3+:
  - `packages[].checksums[]` with `algorithm` and `checksumValue`

- SPDX v3.0.1+:
  - `software_File.verifiedUsing[]` with `Hash` elements

- CycloneDX v1.4+:
  - `components[].hashes[]` with `alg` and `content`

## SEBI CSCRF §4 Fields Not Supported by SBOM Formats

| SEBI Requirement | Why Ignored |
|------------------|-------------|
| Encryption used (§4.d) | No standard SBOM data field. Encryption status is deployment/runtime metadata. |
| Frequency of updates (§4.f) | Process metadata. Describes how often the SBOM is refreshed. |
| Access control (§4.h) | Governance metadata. Describes who can access the SBOM. |
| Methods for accommodating occasional incidental errors (§4.i) | Process/policy attribute. Describes organizational error-handling practices. |

Organizations must address these four requirements through **operational procedures and governance frameworks** outside the scope of automated SBOM tooling.

## SEBI CSCRF Field Summary Table

| # | Field | Level | SEBI Section | Score Impact |
|---|-------|-------|--------------|--------------|
| 1 | License information | Component | §4.a | Required |
| 2 | Name of the supplier | Component | §4.b | Required |
| 3 | All primary components with transitive deps | Document + Component | §4.c | Required |
| 4 | Known unknown (completeness) | Document + Component | §4.g | Required |
| 5 | Cryptographic hash | Component | §4.e | Required |
| 6 | Encryption used | — | §4.d | Ignored |
| 7 | Frequency of updates | — | §4.f | Ignored |
| 8 | Access control | — | §4.h | Ignored |
| 9 | Error handling methods | — | §4.i | Ignored |

## How to evaluate your SBOM against SEBI CSCRF

At this point, we've looked at why SEBI CSCRF exists and what each field expects. The next natural question is:

> How do you actually check whether your SBOM meets SEBI requirements?

This is where [sbomqs](https://github.com/interlynk-io/sbomqs) comes in.

**sbomqs** is an open-source CLI tool that evaluates SBOMs after they are generated. It checks both SBOM quality and compliance against standard frameworks, including SEBI CSCRF.

Run a single command to score your SBOM against SEBI:

```bash
sbomqs score --profile sebi your-sbom.spdx.json

or 

sbomqs score --profile sebi-cscrf your-sbom.spdx.json
```

And the output looks like this:

```bash
SBOM Quality Score: 10.0/10.0     Grade: A    Components: 2      EngineVersion: 6    File: complete-valid.spdx23.json


+----------------+-------------------------+------------------------+--------------------------------+
|    PROFILE     |         FEATURE         |         STATUS         |              DESC              |
+----------------+-------------------------+------------------------+--------------------------------+
| SEBI CSCRF     | comp_license            | 10.0/10.0              | license information (concluded  |
|                |                         |                        | or declared) declared for all  |
|                |                         |                        | components                     |
+                +-------------------------+------------------------+--------------------------------+
|                | comp_supplier           | 10.0/10.0              | supplier name declared for all |
|                |                         |                        | components                     |
+                +-------------------------+------------------------+--------------------------------+
|                | comp_dependencies         | 10.0/10.0            | dependency relationships       |
|                |                         |                        | declared for all components    |
+                +-------------------------+------------------------+--------------------------------+
|                | comp_hash               | 10.0/10.0              | cryptographic hash declared    |
|                |                         |                        | for all components             |
+                +-------------------------+------------------------+--------------------------------+
|                | comp_known_unknown      | 10.0/10.0              | completeness declaration found |
|                |                         |                        | in CycloneDX compositions      |
+                +-------------------------+------------------------+--------------------------------+
|                | comp_encryption         | 0.0/10.0 (ignored)     | Not supported by SPDX/CycloneDX|
|                |                         |                        | — no standard field for        |
|                |                         |                        | encryption status              |
+                +-------------------------+------------------------+--------------------------------+
|                | sbom_update_frequency   | 0.0/10.0 (ignored)     | Not supported by SPDX/CycloneDX|
|                |                         |                        | — no standard field for update |
|                |                         |                        | frequency                    |
+                +-------------------------+------------------------+--------------------------------+
|                | sbom_access_control     | 0.0/10.0 (ignored)     | Not supported by SPDX/CycloneDX|
|                |                         |                        | — no standard field for access |
|                |                         |                        | control                      |
+                +-------------------------+------------------------+--------------------------------+
|                | sbom_error_handling     | 0.0/10.0 (ignored)     | Not supported by SPDX/CycloneDX|
|                |                         |                        | — no standard field for error- |
|                |                         |                        | handling methods               |
+----------------+-------------------------+------------------------+--------------------------------+

Summary:
Required Fields : 5/5 compliant

Love to hear your feedback https://forms.gle/anFSspwrk7uSfD7Q6
```

The output gives you two clear sections:

- **Required fields** (5 checks): license, supplier, dependencies, hash, and known unknown.
- **Ignored fields** (4 checks, marked `ignored`): encryption, update frequency, access control, and error handling.

Notice the `(ignored)` label in the STATUS column, `sbomqs` clearly distinguishes required from ignored, so you know exactly which fields are actionable in the SBOM versus which require organizational policy.

For detailed compliance evaluation:

```bash
sbomqs compliance --sebi your-sbom.spdx.json
```

This gives you per-component, per-field compliance breakdown with individual scores.

## Conclusion and what's next

In this post, we discussed **SEBI CSCRF**, India's targeted SBOM compliance framework for financial market infrastructure. We looked at the motivation behind it: not exhaustive completeness, but **focused transparency** for high-stakes systems where a single compromised dependency can have systemic consequences.

We discussed SEBI's pragmatic five-field requirement: license, supplier, transitive dependencies, known unknowns, and cryptographic hash. And we discussed the four ignored fields: encryption, update frequency, access control, and error handling, which SEBI acknowledges as operational procedures outside the scope of SBOM data.

We walked through all nine requirements: what SEBI officially expects, why each field matters, and how it maps to SPDX and CycloneDX. And we saw how `sbomqs` evaluates your SBOM against SEBI CSCRF with a single command, clearly separating required from ignored compliance.

If you are building or operating critical technology infrastructure for India's financial markets, aligning with SEBI CSCRF now puts you ahead of the regulatory curve.

In the next post of this series, we'll look at **CERT-In Technical Guidelines v2.0** — India's national cyber security response team's broader SBOM requirements for government and essential services.

## Resources

- [SEBI CSCRF Framework (2024)](https://www.sebi.gov.in) — Official SEBI circular
- [sbomqs GitHub](https://github.com/interlynk-io/sbomqs)
- [sbomqs SEBI compliance docs](https://github.com/interlynk-io/sbomqs/blob/main/docs/reference/sebi-cscrf-compliance.md)
- [SEBI CSCRF Compliance Reference](https://sbom-insights.dev/reference/sebi-cscrf-compliance/)
- [Part 1: NTIA Minimum Elements](https://sbom-insights.dev/posts/ntia-minimum-elements-2021-compliance/)
- [Part 2: FSCT](https://sbom-insights.dev/posts/fsct/)
- [Part 3: BSI TR-03183-2 v1.1](https://sbom-insights.dev/posts/bsi-tr-03183-v1.1-compliance/)
- [Part 4: BSI TR-03183-2 v2.0](https://sbom-insights.dev/posts/bsi-tr-03183-v2.0-compliance/)
