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

The **Securities and Exchange Board of India 🇮🇳 (SEBI)** introduced the **Cyber Security and Cyber Resilience Framework (CSCRF)** in August 2024. The framework establishes cybersecurity and cyber resilience requirements for SEBI-regulated entities (REs). Under its cybersecurity supply chain risk management requirements, REs must obtain and maintain SBOMs for software used in their core and critical business operations.

Unlike broader frameworks such as **NTIA** (USA) and **BSI** (Germany), which address software supply chain transparency more generally, SEBI CSCRF takes a sector-specific approach. It focuses on India's securities market ecosystem, including market infrastructure institutions and other SEBI-regulated entities.

This focus is important. A compromised software dependency in a trading engine or settlement system could have consequences far beyond a single organization. By requiring SBOMs, SEBI aims to improve visibility into the software components used across these systems.

> **Why do financial markets need SBOMs?** Because you cannot secure what you cannot see. Regulated entities need to know which software components are present in their systems, who supplies them, what licenses they use, and whether their dependency relationships are fully captured.

### Understanding the scope of the SBOM requirement

The original CSCRF framework, under **GV.SC.S5**, requires REs to obtain SBOMs for existing critical systems and for new critical-system software products and Software-as-a-Service (SaaS) applications at the time of procurement.

SEBI subsequently clarified the scope through its **[Frequently Asked Questions (FAQs) published on June 11, 2025](https://www.sebi.gov.in/sebi_data/faqfiles/jun-2025/1749647139924.pdf)**.

The FAQs make the scope broader and clearer: SBOMs are expected for software and applications required for an RE's **core and critical business operations**, regardless of whether the software is developed in-house or obtained from a third party. The SBOM should document the software's components, dependencies, and their relationships.

This means the requirement should not be interpreted as applying only to software purchased from external vendors. Internally developed applications used for core and critical business operations are also within the scope described in the FAQ.

The FAQs also address situations where an SBOM cannot be obtained for legacy or proprietary systems. In such cases, the exception requires approval from the Board, Partners, or Proprietor, along with appropriate limitations, rationale, and a risk-management approach.

The exception is not a general exemption from the SBOM requirement. It applies where an SBOM cannot be obtained, and the reason and associated risk must be documented and approved.

### Beyond the nine fields: Obtaining and maintaining SBOMs

The nine SBOM elements listed under **GV.SC.S5(4)** are not the only SBOM-related obligations in SEBI CSCRF. The framework also specifies when organizations must obtain and maintain SBOMs.

Some important obligations include:

- **Existing critical systems:** The original August 2024 framework required REs to obtain SBOMs for existing critical systems within six months from the issuance of the CSCRF.
- **New critical systems:** SBOMs must be obtained at the time of procurement for new critical-system software products and SaaS applications.
- **Keeping SBOMs updated:** SBOMs must be updated with every software upgrade or change.
- **Legacy and proprietary systems:** Where an SBOM cannot be obtained, the Board, Partners, or Proprietor must approve the exception with appropriate limitations, rationale, and a risk-management approach.
- **Vendor empanelment:** Market Infrastructure Institutions (MIIs) must include SBOM requirements as part of their application software vendor empanelment criteria.

**A note on implementation timelines:** The six-month period was the original transition timeline specified in the August 2024 framework. SEBI subsequently issued extensions for adoption and implementation of the CSCRF, including circulars dated March 28, 2025, and June 30, 2025. The June 30 circular extended the compliance timeline by two months, until August 31, 2025, for REs other than MIIs, KYC Registration Agencies (KRAs), and Qualified Registrars to an Issue and Share Transfer Agents (QRTAs). These were framework implementation extensions; they should not be confused with a change to the SBOM fields themselves.

This makes it clear that SEBI's expectations go beyond generating an SBOM. They also cover its procurement, maintenance, and governance throughout the software lifecycle.

### Applicability for entities under multiple regulators

Another important clarification was introduced through SEBI's **[Technical Clarifications dated August 28, 2025](https://www.sebi.gov.in/legal/circulars/aug-2025/technical-clarifications-to-cybersecurity-and-cyber-resilience-framework-cscrf-for-sebi-regulated-entities-res-_96329.html)**.

The clarifications describe a **Principle of Exclusivity** for REs that fall under the purview of multiple regulators. Under this principle, the scope of CSCRF is limited to systems, applications, infrastructure, and processes exclusively used for SEBI-regulated activities.

Shared infrastructure, networks, technology stacks, and security solutions may also fall within SEBI's audit or inspection scope when they are not covered by the audit or inspection scope of the primary regulator and its applicable framework.

This is relevant when determining which systems and activities an RE needs to include in its CSCRF compliance scope. The SBOM requirement should be considered within that applicable scope, rather than assuming that every system operated by a multi-regulator organization automatically falls under SEBI's framework.

## What makes SEBI CSCRF different?

Under **GV.SC.S5(4)**, SEBI CSCRF lists **nine SBOM requirements**. However, there is an important distinction when it comes to automated evaluation: the current **[sbomqs](https://github.com/interlynk-io/sbomqs)** compliance profile evaluates five of these requirements through its implemented SBOM field mappings. The remaining four are reported as not directly evaluated by the profile.

One important clarification: this five-versus-four classification comes from the `sbomqs` implementation and its interpretation of SPDX and CycloneDX. It is not a distinction that SEBI explicitly makes in the framework. SEBI lists all nine requirements, and organizations remain responsible for addressing all of them.

It is also important to distinguish between three things:

1. **A requirement that can be represented in an SBOM format:** The format provides a standard way to express the relevant information.
2. **A requirement that the current `sbomqs` profile evaluates:** The tool has implemented a mapping and validation logic for that information.
3. **A requirement that needs additional operational or governance evidence:** The organization may need to demonstrate how it addresses the requirement outside the SBOM file.

A requirement not evaluated by `sbomqs` does not automatically mean that SPDX or CycloneDX cannot represent any related information. It means the current profile does not evaluate that requirement through its implemented mappings.

Here is what sets SEBI CSCRF apart:

- **Financial sector focus:** SEBI CSCRF applies to SEBI-regulated entities across India's securities market ecosystem. It is not a universal requirement for every software vendor in India. This makes its scope sector-specific, with particular importance for organizations operating systems that support core and critical business operations.

- **Focused and actionable requirements:** SEBI lists nine SBOM-related requirements covering component identification, dependencies, integrity, and operational practices.

- **Separation of SBOM data and operational responsibilities:** Some requirements can be assessed using information in an SBOM, while others require evidence of organizational processes and controls. The current `sbomqs` profile reflects this distinction by scoring five requirements and marking four as not directly evaluated.

Now, let's walk through each of the nine requirements.

## SEBI CSCRF: Nine SBOM requirements

The following requirements are listed under **GV.SC.S5(4)(a) to GV.SC.S5(4)(i)**.

The interpretations, accepted values, and format mappings discussed below reflect the `sbomqs` implementation. They should not be confused with additional field-level specifications issued by SEBI.

### 1. License Information

**Official requirement — GV.SC.S5(4)(a):**

> "License information"

SEBI asks organizations to provide license information for their software components.

*Why does this matter?* Because license compliance is an important part of software supply chain risk management. A component with an incompatible or unknown license can expose an organization to legal liabilities, which may eventually translate into financial and reputational risks.

SEBI does not explicitly mandate the use of SPDX license identifiers. However, `sbomqs` uses standardized SPDX license identifiers and expressions wherever applicable because they provide a consistent, machine-readable way to identify component licenses. Clearly identified proprietary or custom licenses may also be represented.

**Examples of license information:**

- Valid SPDX license identifier (e.g., `MIT`, `Apache-2.0`).
- SPDX license expression (e.g., `MIT OR Apache-2.0`).
- Clearly identified proprietary or custom license name.

#### SBOM Mapping

- **SPDX v2.3+:**
  - `packages[].licenseConcluded` (preferred by the profile).
  - `packages[].licenseDeclared` (fallback).

- **SPDX v3.0.1+:**
  - License relationships using `hasConcludedLicense` and `hasDeclaredLicense`, with the corresponding license expression.

- **CycloneDX v1.4+:**
  - `components[].licenses[].license.id` or `license.name`.
  - `components[].licenses[].expression`.

- **CycloneDX v1.6+:**
  - `components[].licenses[].license.acknowledgement`, where the profile distinguishes between `concluded` and `declared` license information.

### 2. Name of the Supplier

**Official requirement — GV.SC.S5(4)(b):**

> "Name of the supplier"

SEBI requires the supplier of a software component to be identifiable.

Here, the distinction is important: SEBI asks for the **supplier**, not necessarily the originator or manufacturer. The supplier is the entity responsible for providing or distributing the component to the organization.

*Why does this matter?* Supply chain attacks can occur at different stages, including software distribution. Knowing who supplies a component helps organizations establish accountability and better understand their software supply chain.

**Examples of supplier information:**

- Organization name (e.g., Apache Software Foundation).
- Person's name, where an individual is the supplier or maintainer.
- Associated contact information, where available.

A contact email can help identify or reach a supplier, but it should not automatically be treated as a substitute for the supplier's name. The profile's validation logic and the SBOM format's supplier semantics matter.

Placeholder values such as `Unknown` or `N/A` should not be treated as meaningful supplier identification.

#### SBOM Mapping

- **SPDX v2.3+:**
  - `packages[].supplier`, identifying a `Person` or `Organization`.

- **SPDX v3.0.1+:**
  - The package's `suppliedBy` relationship to a `Person` or `Organization`.

- **CycloneDX v1.4+:**
  - `components[].supplier.name`.
  - `components[].supplier.contact.email` for associated contact information.

### 3. All Primary Components with Transitive Dependencies and Relationships

**Official requirement — GV.SC.S5(4)(c):**

> "All primary (top level) components with all their transitive dependencies (including third-party dependencies whether in-house or open-source components) and relationships"

This is SEBI's dependency requirement, and the key word here is **transitive**.

It is not limited to direct dependencies or top-level components. Instead, it requires visibility into the dependency graph, including third-party, open-source, and in-house components, along with their relationships.

For example, consider an application that directly depends on Library A. Library A may further depend on Libraries B and C. Those dependencies may also have their own dependencies. An SBOM should capture the dependency relationships across this graph, rather than listing only the application's direct dependencies.

`sbomqs` evaluates the **structural integrity** of this graph by checking whether dependency relationships are declared, whether dependency references resolve to actual components, and whether components are connected to a primary component through the declared relationships. Orphaned components (those with no dependency path connecting them to a primary component) can be flagged as gaps.

> **Important limitation:** `sbomqs` cannot independently verify whether the SBOM producer has discovered every actual transitive dependency in the software. That depends on the scanning and discovery tools used during SBOM generation. For example, a producer could declare only five dependencies when the software actually contains fifty. `sbomqs` may still give the declared dependency graph a high structural integrity score. In other words, structural integrity is necessary, but it is not sufficient to guarantee exhaustive dependency discovery.

#### SBOM Mapping

- **SPDX v2.3+:**
  - `relationships[]` with relationship types such as `DEPENDS_ON`.
  - Other relationships, such as `DESCRIBES` and `CONTAINS`, provide additional context about the described package and its contents; they should not be treated as interchangeable with dependency relationships.

- **SPDX v3.0.1+:**
  - `Relationship` with relationship types such as `dependsOn`, `contains`, and `describes`, according to the relationship being represented.

- **CycloneDX v1.4+:**
  - `dependencies[]` graph with `ref` and `dependsOn[]`.

### 4. Known Unknown (Incomplete Dependency Graph)

**Official requirement — GV.SC.S5(4)(g):**

> "Known unknown (where a SBOM does not include a full dependency graph)"

This is one of SEBI's most distinctive requirements. It asks organizations to make the incompleteness of a dependency graph visible rather than silently presenting a partial graph as complete.

The focus here is on transparency. If the SBOM producer knows that some dependencies are missing or cannot be discovered, that limitation should be acknowledged.

**Completeness states represented by the formats include:**

- **Complete:** The dependency information is declared to be complete.
- **Incomplete:** The dependency information is partial, and its incompleteness is acknowledged.
- **Unknown / No assertion:** The producer makes no assertion about the completeness of the dependency graph.

An explicit incomplete or unknown declaration is different from silently omitting a completeness statement. The former communicates a limitation to the consumer; the latter may leave the consumer unaware that the dependency information is incomplete.

> **Important limitation:** The `sbomqs` profile does not evaluate this requirement through a native completeness field in SPDX 2.3. Organizations using SPDX 2.3 should be aware of this limitation when interpreting the profile's output. SPDX 3.0 and CycloneDX provide ways to express completeness information that the profile can evaluate.

#### SBOM Mapping

- **SPDX v3.0.1+:**
  - `Relationship.completeness`, with values such as `complete`, `incomplete`, or `noAssertion`.

- **CycloneDX v1.4+:**
  - `compositions[].aggregate`, with values such as `complete`, `incomplete`, or `unknown`.

- **SPDX v2.3:**
  - The current profile does not evaluate this requirement through a native dependency-completeness field.

### 5. Cryptographic Hash of the Components

**Official requirement — GV.SC.S5(4)(e):**

> "Cryptographic hash of the components"

SEBI requires cryptographic hashes for software components to support integrity verification. These hashes help organizations verify that a component has not been modified or tampered with.

SEBI does not prescribe a specific hashing algorithm in this requirement. The `sbomqs` profile applies its own algorithm-strength assessment: it accepts commonly used strong algorithms while flagging weaker algorithms such as MD5 and SHA-1.

**Examples of hash algorithms assessed by the profile:**

- **Strong:** `SHA-256`, `SHA-384`, `SHA-512`, `SHA3-256`, `SHA3-384`, `SHA3-512`, etc.
- **Weak (accepted but flagged):** `MD5`, `SHA-1`.

This classification reflects the profile's validation logic. It should not be interpreted as an algorithm list prescribed by SEBI.

#### SBOM Mapping

- **SPDX v2.3+:**
  - `packages[].checksums[]` with `algorithm` and `checksumValue`.

- **SPDX v3.0.1+:**
  - `verifiedUsing` with corresponding `Hash` elements for software packages and files.

- **CycloneDX v1.4+:**
  - `components[].hashes[]` with `alg` and `content`.

The five requirements discussed above are the requirements currently evaluated by the `sbomqs` SEBI profile through its implemented SBOM field mappings. However, SEBI CSCRF goes beyond the information directly evaluated by this profile.

The remaining four requirements focus on encryption, update frequency, access control, and error handling. Let's look at each of them.

## SEBI CSCRF requirements not directly evaluated by sbomqs

| SEBI Requirement | Why it is not directly evaluated by the current profile |
|---|---|
| Encryption used — GV.SC.S5(4)(d) | The current profile does not evaluate this requirement through an implemented mapping. Relevant cryptographic information may be represented in other models or contexts, but it is not currently scored by this profile. |
| Frequency of updates — GV.SC.S5(4)(f) | Describes how frequently the SBOM is updated. This requires evidence of the organization's update and maintenance process. |
| Access control — GV.SC.S5(4)(h) | Concerns who can access the SBOM and how access is controlled. This requires evidence of access-control practices. |
| Methods for accommodating occasional incidental errors — GV.SC.S5(4)(i) | Concerns the organization's methods and processes for handling incidental errors in SBOM information. |

These four requirements are not necessarily less important just because they are not directly evaluated by `sbomqs`.

Organizations must still address them through appropriate operational procedures, governance frameworks, and supporting evidence. The fact that the current `sbomqs` profile does not score them does not mean organizations can ignore them.

## SEBI CSCRF Field Summary Table

Now that we have covered all nine requirements, let's bring them together in one place.

| # | Field | Level | SEBI Reference | Evaluation by sbomqs |
|---|---|---|---|---|
| 1 | License information | Component | GV.SC.S5(4)(a) | Scored |
| 2 | Name of the supplier | Component | GV.SC.S5(4)(b) | Scored |
| 3 | Primary components, transitive dependencies, and relationships | Document + Component | GV.SC.S5(4)(c) | Scored |
| 4 | Encryption used | Context-dependent | GV.SC.S5(4)(d) | Not directly evaluated |
| 5 | Cryptographic hash | Component | GV.SC.S5(4)(e) | Scored |
| 6 | Frequency of updates | Process | GV.SC.S5(4)(f) | Not directly evaluated |
| 7 | Known unknown (completeness) | Document | GV.SC.S5(4)(g) | Scored |
| 8 | Access control | Governance | GV.SC.S5(4)(h) | Not directly evaluated |
| 9 | Methods for accommodating occasional incidental errors | Process | GV.SC.S5(4)(i) | Not directly evaluated |

As the table shows, `sbomqs` evaluates five requirements through its current profile implementation. The remaining four are included for awareness but do not contribute to the score.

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
|                | comp_encryption         | 0.0/10.0 (ignored)     | Not evaluated by the current   |
|                |                         |                        | SEBI profile                   |
+                +-------------------------+------------------------+--------------------------------+
|                | sbom_update_frequency   | 0.0/10.0 (ignored)     | Not evaluated by the current   |
|                |                         |                        | SEBI profile                   |
+                +-------------------------+------------------------+--------------------------------+
|                | sbom_access_control     | 0.0/10.0 (ignored)     | Not evaluated by the current   |
|                |                         |                        | SEBI profile                   |
+                +-------------------------+------------------------+--------------------------------+
|                | sbom_error_handling     | 0.0/10.0 (ignored)     | Not evaluated by the current   |
|                |                         |                        | SEBI profile                   |
+----------------+-------------------------+------------------------+--------------------------------+

Summary:
Required Fields : 5/5 compliant
```

The output separates the evaluation into two groups:

- **Scored fields (5 checks):** License, supplier, dependencies, hash, and known unknown.
- **Not-scored fields (4 checks):** Encryption, update frequency, access control, and error handling.

Notice the `(ignored)` label in the `STATUS` column. It indicates that these requirements are not included in the current profile's score. They still need to be addressed by the organization.

**Important:** A 10/10 score from `sbomqs` does not mean an organization is fully compliant with SEBI CSCRF. It indicates that the SBOM satisfies the five requirements evaluated by the tool. The remaining four requirements, along with SEBI's broader SBOM procurement, scope, maintenance, and governance obligations, must be addressed separately by the organization.

Think of `sbomqs` as an SBOM quality and compliance assessment tool, not a complete SEBI compliance certification mechanism.

For a more detailed compliance evaluation, you can also run:

```bash
sbomqs compliance --sebi your-sbom.spdx.json
```

This provides a per-component, per-field compliance breakdown, along with individual scores, helping you identify exactly where your SBOM meets the requirements and where improvements are needed.

## Conclusion and What's Next

In this post, we explored **SEBI CSCRF**, India's sector-specific cybersecurity framework for its securities market ecosystem. We looked at the motivation behind it: improving software supply chain transparency and managing risks in critical systems where a compromised software dependency could have consequences beyond a single organization.

We explored all nine SBOM requirements listed under GV.SC.S5(4), including license information, supplier details, transitive dependencies, known unknowns, cryptographic hashes, and the four operational and governance-related requirements.

We also examined how these requirements relate to SPDX and CycloneDX, and where automated evaluation has limitations. In particular, we distinguished between information that can be represented in an SBOM format and information that the current `sbomqs` profile actually evaluates.

Finally, we saw how `sbomqs` evaluates five of the nine requirements using a single command. A passing score is useful for assessing those five checks, but it should not be mistaken for complete SEBI CSCRF compliance.

Beyond the nine fields, we also looked at SEBI's expectations around obtaining SBOMs for software used in core and critical business operations, maintaining them through software upgrades and changes, and handling legacy or proprietary systems where an SBOM cannot be obtained. We also covered the later clarifications on implementation timelines and applicability for entities under multiple regulators.

For organizations building or operating technology infrastructure in India's securities market, understanding and aligning with SEBI CSCRF is an important step towards improving software supply chain transparency and managing operational risk.

In the next post of this series, we'll explore **CERT-In Technical Guidelines v2.0** and their broader SBOM requirements for government organizations and essential services.

## Resources

### SEBI documents

- [SEBI CSCRF Framework (2024)](https://www.sebi.gov.in/legal/circulars/aug-2024/cybersecurity-and-cyber-resilience-framework-cscrf-for-sebi-regulated-entities-res-_85964.html) — Original framework, August 20, 2024.
- [SEBI CSCRF FAQs](https://www.sebi.gov.in/sebi_data/faqfiles/jun-2025/1749647139924.pdf) — Frequently Asked Questions, June 11, 2025. Includes clarifications on the scope of SBOM requirements.
- [Clarifications to CSCRF (December 2024)](https://www.sebi.gov.in/legal/circulars/dec-2024/clarifications-to-cybersecurity-and-cyber-resilience-framework-cscrf-for-sebi-regulated-entities-res-_90401.html) — December 31, 2024.
- [Extension towards Adoption and Implementation of CSCRF (March 2025)](https://www.sebi.gov.in/legal/circulars/mar-2025/extension-towards-adoption-and-implementation-of-cybersecurity-and-cyber-resilience-framework-cscrf-for-sebi-regulated-entities-res-_93146.html) — March 28, 2025.
- [Clarifications to CSCRF (April 2025)](https://www.sebi.gov.in/legal/circulars/apr-2025/clarifications-to-cybersecurity-and-cyber-resilience-framework-cscrf-for-sebi-regulated-entities-res-_93734.html) — April 30, 2025.
- [Extension towards Adoption and Implementation of CSCRF (June 2025)](https://www.sebi.gov.in/legal/circulars/jun-2025/extension-towards-adoption-and-implementation-of-cybersecurity-and-cyber-resilience-framework-cscrf-for-sebi-regulated-entities-res-_94902.html) — June 30, 2025.
- [Technical Clarifications to CSCRF (August 2025)](https://www.sebi.gov.in/legal/circulars/aug-2025/technical-clarifications-to-cybersecurity-and-cyber-resilience-framework-cscrf-for-sebi-regulated-entities-res-_96329.html) — August 28, 2025.

### SBOM tooling and specifications

- [sbomqs GitHub](https://github.com/interlynk-io/sbomqs)
- [sbomqs SEBI compliance documentation](https://github.com/interlynk-io/sbomqs/blob/main/docs/reference/sebi-cscrf-compliance.md)
- [SEBI CSCRF Compliance Reference](https://sbom-insights.dev/reference/sebi-cscrf-compliance/)
- [SPDX Specifications](https://spdx.dev/specifications/)
- [CycloneDX Specification](https://cyclonedx.org/specification/)

### Previous posts in this series

- [Part 1: NTIA Minimum Elements](https://sbom-insights.dev/posts/ntia-minimum-elements-2021-compliance/)
- [Part 2: FSCT](https://sbom-insights.dev/posts/fsct/)
- [Part 3: BSI TR-03183-2 v1.1](https://sbom-insights.dev/posts/bsi-tr-03183-v1.1-compliance/)
- [Part 4: BSI TR-03183-2 v2.0](https://sbom-insights.dev/posts/bsi-tr-03183-v2.0-compliance/)