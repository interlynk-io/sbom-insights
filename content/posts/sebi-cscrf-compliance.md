+++
date = '2026-12-15T10:00:00+05:30'
draft = false
title = 'SBOM Compliance Series (Part 5): Understanding SEBI CSCRF, 🇮🇳 India Compliance'
categories = ['SBOM', 'Compliance', 'SEBI']
tags = ['SBOM', 'quality', 'scoring', 'compliance', 'sebi', 'cscrf', 'india', 'financial-sector']
author = 'Vivek Sahu'
description = 'Understand SEBI CSCRF SBOM compliance for India’s financial sector. Learn the 5 scored and 4 ignored fields, why they exist, and how to validate your SBOM using sbomqs.'
+++

# SEBI CSCRF: Understanding India's SBOM Compliance Requirements

This is the fifth part of our SBOM compliance series. In the [previous post](https://sbom-insights.dev/posts/bsi-tr-03183-v2.0-compliance/), we explored [**BSI TR-03183-2 v2.0**](https://sbom-insights.dev/posts/bsi-tr-03183-v2.0-compliance/), Germany's SBOM compliance framework.

In this post, we'll explore **SEBI CSCRF (Cyber Security and Cyber Resilience Framework)**, introduced by India's Securities and Exchange Board of India. We'll look at what it requires from an SBOM, how its requirements differ from other global frameworks, and how you can assess SBOM compliance.

## Context

The **Securities and Exchange Board of India 🇮🇳 (SEBI)** introduced the **Cyber Security and Cyber Resilience Framework (CSCRF)** in August 2024. The framework establishes cybersecurity and cyber resilience requirements for SEBI-regulated entities (REs). Under its supply chain risk management requirements, REs must obtain and maintain SBOMs for their critical systems and relevant software procurements.

Unlike broader frameworks such as **NTIA** (USA) and **BSI** (Germany), which address software supply chain transparency more generally, SEBI CSCRF takes a sector-specific approach. It focuses on India's securities market ecosystem, including market infrastructure institutions and other SEBI-regulated entities.

This focus is important. A compromised software dependency in a trading engine or settlement system could have consequences far beyond a single organization. By requiring SBOMs, SEBI aims to improve visibility into the software components used across these systems.

> **Why do financial markets need SBOMs?** Because you cannot secure what you cannot see. Regulated entities need to know which software components are present in their critical systems, who supplied them, what licenses they use, and whether their dependency relationships are fully captured.

### Beyond the nine fields: Obtaining and maintaining SBOMs

The nine fields listed under §4 are not the only SBOM-related obligations in SEBI CSCRF. Under its cybersecurity supply chain risk management requirements, the framework also specifies when organizations must obtain and maintain SBOMs.

Some important obligations include:

- **Existing critical systems:** REs were required to obtain SBOMs for their existing critical systems within six months of the framework's issuance. This was the original transition timeline established in August 2024.
- **New critical systems:** SBOMs must be obtained at the time of procurement for new software products and Software-as-a-Service (SaaS) applications used in critical systems.
- **Keeping SBOMs updated:** SBOMs must be updated with every software upgrade or change.
- **Legacy and proprietary systems:** Where an SBOM cannot be obtained, the Board, Partners, or Proprietor of the organization must approve the exception with appropriate limitations, rationale, and a risk-management approach.
- **Vendor empanelment:** Market Infrastructure Institutions (MIIs) must include SBOM requirements as part of their application software vendor empanelment criteria.

This makes it clear that SEBI's expectations go beyond generating an SBOM. They also cover its procurement, maintenance, and governance throughout the software lifecycle.

## What makes SEBI CSCRF different?

Section 4 of SEBI CSCRF lists **nine SBOM requirements**. However, there is an important distinction when it comes to automated evaluation: only **five of these requirements** can be directly evaluated using standard SBOM fields in formats such as SPDX and CycloneDX. The remaining four do not have corresponding standard fields used by the `sbomqs` compliance profile.

One important clarification: this five-versus-four classification comes from the `sbomqs` implementation and its interpretation of SPDX and CycloneDX. It is not a distinction that SEBI explicitly makes in the framework. SEBI lists all nine requirements, and organizations remain responsible for addressing all of them.

This distinction matters. SEBI provides a focused set of SBOM requirements covering component identification, integrity, and transparency. It also includes operational and governance-related requirements that cannot be directly evaluated through standard SBOM field mappings.

Here is what sets SEBI CSCRF apart:

- **Financial sector focus:** SEBI CSCRF applies to SEBI-regulated entities across India's securities market ecosystem. It is not a universal requirement for every software vendor in India. This makes its scope sector-specific, with particular importance for organizations operating critical systems.

- **Focused and actionable requirements:** Rather than prescribing the extensive component-level requirements found in BSI TR-03183-2 v2.1 or the broader practices covered by the NTIA Minimum Elements, SEBI lists nine SBOM-related requirements covering component identification, dependencies, integrity, and operational practices.

- **Separation of SBOM data and operational responsibilities:** Four of the nine requirements — encryption used, update frequency, access control, and error handling — are not directly evaluated by `sbomqs` because standard SPDX and CycloneDX fields do not provide the mappings used by its compliance profile. Organizations need to address these through their operational procedures and governance frameworks.

Now, let's walk through each of the nine requirements.

## SEBI CSCRF §4 Required Fields

SEBI CSCRF §4 lists nine requirements. As mentioned earlier, `sbomqs` evaluates **five** that can be directly represented through standard SPDX and CycloneDX field mappings. The remaining four appear in the compliance report for awareness but do not contribute to the score.

The interpretations, accepted values, and format mappings discussed below reflect the `sbomqs` implementation. They should not be confused with additional field-level specifications issued by SEBI.

### 1. License Information

**Official definition (§4.a):**

> "License information"

This is perhaps the simplest field definition among the compliance frameworks we have covered so far. SEBI simply asks organizations to provide license information for their software components.

*Why does this matter?* Because license compliance is a **precondition for operational risk management** in regulated environments. A component with an incompatible or unknown license can expose an organization to legal liabilities, which may eventually translate into financial and reputational risks.

SEBI does not explicitly mandate the use of SPDX license identifiers. However, `sbomqs` uses standardized SPDX license identifiers and expressions wherever applicable because they provide a consistent, machine-readable way to identify component licenses. Clearly identified proprietary or custom licenses are also accepted.

**Accepted values:**

- Valid SPDX license identifier (e.g., `MIT`, `Apache-2.0`).
- SPDX license expression (e.g., `MIT OR Apache-2.0`).
- Proprietary or custom license name with clear identification.

#### SBOM Mapping

- **SPDX v2.3+:**
  - `packages[].licenseConcluded` (preferred).
  - `packages[].licenseDeclared` (fallback).

- **SPDX v3.0.1+:**
  - `Relationship` with `relationshipType: hasConcludedLicense` → `simplelicensing_LicenseExpression` (primary).
  - `Relationship` with `relationshipType: hasDeclaredLicense` → `simplelicensing_LicenseExpression` (fallback).

- **CycloneDX v1.4+:**
  - `components[].licenses[].license.id` or `license.name`.
  - `components[].licenses[].expression`.

- **CycloneDX v1.6+:**
  - `components[].licenses[].license.acknowledgement`: `"concluded"` (primary) or `"declared"` (fallback).

### 2. Name of the Supplier

**Official definition (§4.b):**

> "Name of the supplier"

SEBI requires every software component to have an identifiable supplier. Here, the distinction is important: SEBI asks for the **supplier**, not necessarily the originator or manufacturer. The supplier is the entity responsible for providing or distributing the component to the organization.

*Why does this matter?* In financial markets, supply chain attacks can occur at different stages, including the distribution of software. Knowing who supplies a component helps organizations establish accountability and better understand their software supply chain.

**Accepted values:**

- Organization name (e.g., Apache Software Foundation).
- Person's name (for individually maintained projects).
- Valid email address (as a machine-readable identifier).

> Placeholder values such as `Unknown` or `N/A` are **not accepted**.

**SBOM Mapping:**

- **SPDX v2.3+:**
  - `packages[].supplier`: `Person:` or `Organization:` with a name or email address.

- **SPDX v3.0.1+:**
  - `software_Package.suppliedBy` → `Organization.name` / `Organization.externalIdentifiers` (email) or `Person.name` / `Person.externalIdentifiers` (email).

- **CycloneDX v1.4+:**
  - `components[].supplier.name`.
  - `components[].supplier.contact.email`.

### 3. All Primary Components with Transitive Dependencies and Relationships

**Official definition (§4.c):**

> "All primary (top level) components with all their transitive dependencies (including third-party dependencies whether in-house or open-source components) and relationships"

This is SEBI's dependency requirement, and the key word here is **transitive**. It is not limited to direct dependencies or top-level components. Instead, it requires a complete dependency graph that includes third-party, open-source, and in-house components, along with their relationships.

`sbomqs` evaluates the **structural integrity** of this graph by checking whether dependencies are declared, whether all dependency references resolve to actual components, and whether every component is reachable from a primary component. Orphaned components (those with no dependency path connecting them to a primary component) are flagged as gaps.

> **Important limitation:** `sbomqs` cannot verify whether the SBOM producer has discovered every actual transitive dependency in the software. That depends on the scanning and discovery tools used during SBOM generation. For example, a producer could declare only 5 dependencies when the software actually contains 50. `sbomqs` may still give the declared dependency graph a high structural integrity score. In other words, structural integrity is necessary, but it is not sufficient to guarantee exhaustive dependency discovery.

**SBOM Mapping:**

- **SPDX v2.3+:**
  - `relationships[]` with `relationshipType: DEPENDS_ON`, `CONTAINS`, or `DESCRIBES`.

- **SPDX v3.0.1+:**
  - `Relationship` with `relationshipType: dependsOn`, `contains`, or `describes`.

- **CycloneDX v1.4+:**
  - `dependencies[]` graph with `ref` and `dependsOn[]`.

### 4. Known Unknown (Incomplete Dependency Graph)

**Official definition (§4.g):**

> "Known unknown (where a SBOM does not include a full dependency graph)"

This is one of SEBI's most distinctive requirements. It asks the SBOM producer to **explicitly declare when the dependency graph is incomplete**. The focus here is on transparency rather than structural correctness. Producers should acknowledge known gaps instead of silently presenting a partial dependency graph as complete.

**Accepted values:**

- **Complete:** All dependencies have been enumerated.
- **Incomplete:** The dependency graph is partial, and its incompleteness is acknowledged.
- **Unknown / No assertion:** The producer makes no assertion about the completeness of the dependency graph.

An explicit `Unknown` or `No assertion` is accepted, but it scores lower than an explicit completeness declaration. An absent completeness declaration is treated as a gap in formats that support this information.

> **Important limitation:** SPDX 2.3 does not provide a standard field to declare dependency graph completeness. As a result, `sbomqs` marks this requirement as **ignored for SPDX 2.3**. Organizations using SPDX 2.3 should consider upgrading to SPDX 3.0 or CycloneDX to represent this information and evaluate this SEBI requirement directly.

**SBOM Mapping:**

- **SPDX v3.0.1+:**
  - `Relationship.completeness`: `"complete"`, `"incomplete"`, or `"noAssertion"`.

- **CycloneDX v1.4+:**
  - `compositions[].aggregate`: `"complete"`, `"incomplete"`, or `"unknown"`.

- **SPDX v2.3+:**
  - **No native field.** Evaluation is ignored by `sbomqs`.

### 5. Cryptographic Hash of the Components

**Official definition (§4.e):**

> "Cryptographic hash of the components"

SEBI requires cryptographic hashes for software components to support integrity verification. These hashes help organizations verify that a component has not been modified or tampered with.

Unlike BSI TR-03183-2 v2.1, which specifically mandates SHA-512, SEBI does not prescribe a particular hashing algorithm. Instead, `sbomqs` accepts SHA-256 and stronger algorithms while flagging weaker algorithms such as MD5 and SHA-1.

**Accepted values:**

- **Strong:** `SHA-256`, `SHA-384`, `SHA-512`, `SHA3-256`, `SHA3-384`, `SHA3-512`, etc.
- **Weak (accepted but flagged):** `MD5`, `SHA-1`.

**SBOM Mapping:**

- **SPDX v2.3+:**
  - `packages[].checksums[]` with `algorithm` and `checksumValue`.

- **SPDX v3.0.1+:**
  - `software_Package.verifiedUsing[]` with `Hash` elements.
  - `software_File.verifiedUsing[]` with `Hash` elements.

- **CycloneDX v1.4+:**
  - `components[].hashes[]` with `alg` and `content`.

The five requirements discussed above can be evaluated through standard SBOM field mappings in SPDX and CycloneDX. However, SEBI CSCRF goes beyond the information that can be directly evaluated from an SBOM file.

The remaining four requirements focus on encryption, update frequency, access control, and error handling. These are not directly mapped to standard SBOM fields in the `sbomqs` compliance profile. Let's look at each of them.

## SEBI CSCRF §4 Requirements Not Directly Evaluated by sbomqs

| SEBI Requirement | Why Not Directly Evaluated |
|------------------|-------------|
| Encryption used (§4.d) | No standard SBOM data field used by the profile. Encryption status is typically deployment/runtime metadata. |
| Frequency of updates (§4.f) | Process metadata. Describes how often the SBOM is refreshed. |
| Access control (§4.h) | Governance metadata. Describes who can access the SBOM. |
| Methods for accommodating occasional incidental errors (§4.i) | Process/policy attribute. Describes organizational error-handling practices. |

These four requirements are not necessarily less important just because they cannot be represented through the standard SBOM field mappings used by `sbomqs`. Organizations must address them through **operational procedures and governance frameworks**, outside the scope of automated SBOM generation and validation tools.

Remember, these requirements are still part of SEBI CSCRF. The fact that `sbomqs` does not score them does not mean organizations can ignore them.

## SEBI CSCRF Field Summary Table

Now that we have covered all nine requirements, let's bring them together in one place. The table below summarizes each field, its scope within an SBOM, the corresponding SEBI section, and whether `sbomqs` evaluates it.

| # | Field | Level | SEBI Section | Evaluation by sbomqs |
|---|-------|-------|--------------|----------------------|
| 1 | License information | Component | §4.a | Scored |
| 2 | Name of the supplier | Component | §4.b | Scored |
| 3 | All primary components with transitive dependencies | Document + Component | §4.c | Scored |
| 4 | Known unknown (completeness) | Document + Component | §4.g | Scored |
| 5 | Cryptographic hash | Component | §4.e | Scored |
| 6 | Encryption used | — | §4.d | Not scored |
| 7 | Frequency of updates | — | §4.f | Not scored |
| 8 | Access control | — | §4.h | Not scored |
| 9 | Error handling methods | — | §4.i | Not scored |

As the table shows, `sbomqs` evaluates five requirements that can be mapped to standard SBOM fields. The remaining four are included in the report for awareness but do not contribute to the score.

## How to Evaluate Your SBOM Against SEBI CSCRF

So far, we've explored why SEBI CSCRF requires SBOMs and what each of its nine requirements expects. The next natural question is:

> How do you actually check whether your SBOM meets SEBI requirements?

This is where [**sbomqs**](https://github.com/interlynk-io/sbomqs) comes in.

`sbomqs` is an open-source CLI tool that evaluates SBOMs after they are generated. It assesses both SBOM quality and compliance against established frameworks, including SEBI CSCRF.

You can evaluate your SBOM against SEBI CSCRF using a single command:

```bash
sbomqs score --profile sebi your-sbom.spdx.json

# Alternatively:
sbomqs score --profile sebi-cscrf your-sbom.spdx.json
```

And the output looks something like this:

```bash
SBOM Quality Score: 10.0/10.0     Grade: A    Components: 2      EngineVersion: 6    File: complete-valid.cdx.json


+----------------+-------------------------+------------------------+--------------------------------+
|    PROFILE     |         FEATURE         |         STATUS         |              DESC              |
+----------------+-------------------------+------------------------+--------------------------------+
| SEBI CSCRF     | comp_license            | 10.0/10.0              | license information (concluded |
|                |                         |                        | or declared) declared for all  |
|                |                         |                        | components                     |
+                +-------------------------+------------------------+--------------------------------+
|                | comp_supplier           | 10.0/10.0              | supplier name declared for all |
|                |                         |                        | components                     |
+                +-------------------------+------------------------+--------------------------------+
|                | comp_dependencies       | 10.0/10.0              | dependency relationships       |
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
|                |                         |                        | frequency                      |
+                +-------------------------+------------------------+--------------------------------+
|                | sbom_access_control     | 0.0/10.0 (ignored)     | Not supported by SPDX/CycloneDX|
|                |                         |                        | — no standard field for access |
|                |                         |                        | control                        |
+                +-------------------------+------------------------+--------------------------------+
|                | sbom_error_handling     | 0.0/10.0 (ignored)     | Not supported by SPDX/CycloneDX|
|                |                         |                        | — no standard field for error- |
|                |                         |                        | handling methods               |
+----------------+-------------------------+------------------------+--------------------------------+

Summary:
Required Fields : 5/5 compliant

Love to hear your feedback https://forms.gle/anFSspwrk7uSfD7Q6
```

The output separates the evaluation into two groups:

- **Scored fields (5 checks):** License, supplier, dependencies, hash, and known unknown.
- **Not-scored fields (4 checks):** Encryption, update frequency, access control, and error handling.

Notice the `(ignored)` label in the `STATUS` column. `sbomqs` clearly distinguishes between requirements that can be evaluated directly from the SBOM and those that need to be addressed through organizational policies and procedures.

**Important:** A 10/10 score from `sbomqs` does not mean an organization is fully compliant with SEBI CSCRF. It indicates that the SBOM satisfies the five requirements evaluated by the tool. The remaining four requirements, along with SEBI's broader SBOM procurement and maintenance obligations, must be addressed separately by the organization. Think of `sbomqs` as an SBOM quality and compliance assessment tool, not a complete SEBI compliance certification mechanism.

For a more detailed compliance evaluation, you can also run:

```bash
sbomqs compliance --sebi your-sbom.spdx.json
```

This provides a per-component, per-field compliance breakdown, along with individual scores, helping you identify exactly where your SBOM meets the requirements and where improvements are needed.

## Conclusion and What's Next

In this post, we explored **SEBI CSCRF**, India's sector-specific SBOM compliance framework for its securities market ecosystem. We looked at the motivation behind it: improving software supply chain transparency and managing risks in critical systems where a compromised software dependency could have consequences beyond a single organization.

We explored all nine SBOM requirements listed by SEBI, including license information, supplier details, transitive dependencies, known unknowns, cryptographic hashes, and the four operational and governance-related requirements.

We also examined how these requirements map to SPDX and CycloneDX, where standard SBOM field mappings are available, and where automated evaluation has limitations.

Finally, we saw how `sbomqs` evaluates five of the nine requirements using a single command, clearly distinguishing between requirements that can be validated through standard SBOM fields and those that need separate organizational processes.

Beyond the nine fields, we also looked at SEBI's expectations around obtaining SBOMs during procurement, maintaining them through software upgrades and changes, and handling legacy or proprietary systems where an SBOM cannot be obtained.

For organizations building or operating critical technology infrastructure in India's securities market, understanding and aligning with SEBI CSCRF is an important step towards improving software supply chain transparency and managing operational risk.

In the next post of this series, we'll explore **CERT-In Technical Guidelines v2.0** and their broader SBOM requirements for government organizations and essential services.

## Resources

- [SEBI CSCRF Framework (2024)](https://www.sebi.gov.in/legal/circulars/aug-2024/cybersecurity-and-cyber-resilience-framework-cscrf-for-sebi-regulated-entities-res-_85964.html) — Official SEBI circular, August 20, 2024.
- [sbomqs GitHub](https://github.com/interlynk-io/sbomqs)
- [sbomqs SEBI compliance documentation](https://github.com/interlynk-io/sbomqs/blob/main/docs/reference/sebi-cscrf-compliance.md)
- [SEBI CSCRF Compliance Reference](https://sbom-insights.dev/reference/sebi-cscrf-compliance/)
- [SPDX Specifications](https://spdx.dev/specifications/)
- [CycloneDX Specification](https://cyclonedx.org/specification/)
- [Part 1: NTIA Minimum Elements](https://sbom-insights.dev/posts/ntia-minimum-elements-2021-compliance/)
- [Part 2: FSCT](https://sbom-insights.dev/posts/fsct/)
- [Part 3: BSI TR-03183-2 v1.1](https://sbom-insights.dev/posts/bsi-tr-03183-v1.1-compliance/)
- [Part 4: BSI TR-03183-2 v2.0](https://sbom-insights.dev/posts/bsi-tr-03183-v2.0-compliance/)