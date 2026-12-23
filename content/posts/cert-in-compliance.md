+++
date = '2026-12-17T10:00:00+05:30'
draft = false
title = 'SBOM Compliance Series (Part 6): Understanding CERT-In Technical Guidelines v2.0, 🇮🇳 India Compliance'
categories = ['SBOM', 'Compliance', 'CERT-In']
tags = ['SBOM', 'quality', 'scoring', 'compliance', 'cert-in', 'india', 'government', 'cyber-security']
author = 'Vivek Sahu'
description = 'Explore CERT-In Technical Guidelines v2.0 for SBOM compliance in India. Understand its 21 data fields and six practice areas, and learn how to evaluate 14 data fields and the Known Unknowns practice using the sbomqs CERT-In profile.'
+++

## Overview

This is the sixth part of our SBOM compliance series. In the [previous post](https://sbom-insights.dev/posts/sebi-cscrf-compliance/), we discussed [**SEBI CSCRF**](https://sbom-insights.dev/posts/sebi-cscrf-compliance/), India's SBOM-related requirements for the financial sector.

In this post, we turn our attention to **CERT-In Technical Guidelines, Version 2.0**, published by the Indian Computer Emergency Response Team. The guidelines provide technical recommendations for adopting SBOMs across software consumers, developers, system integrators, and software resellers, particularly in government, public sector, essential services, and organizations involved in software exports and software services.

Let's explore what the guidelines cover, how it's requirements map to existing SBOM formats, and can we evaluate an SBOM using `sbomqs` against cert-in requirements.

## Context

In the modern software ecosystem, products increasingly depend on third-party libraries, open-source packages, and other external components. Without visibility into these components and their dependencies, organizations may struggle to identify vulnerabilities, assess software supply chain risks, and respond effectively to security incidents.

A Software Bill of Materials (SBOM) helps address this challenge by maintaining an inventory of the components that make up a software product. It helps organizations understand what they are using, identify potential risks, and make better-informed security decisions.

Recognizing the importance of software supply chain transparency and security, the **Indian Computer Emergency Response Team (CERT-In)**, which operates under the Ministry of Electronics and Information Technology ([MeitY](https://www.meity.gov.in/)), published its **Technical Guidelines on SBOM, Version 2.0**, on **09.07.2025**.

The document provides guidance on improving software supply chain transparency and security through the adoption of SBOMs. Apart from providing guidance, it also covers the SBOM ecosystem, different levels of SBOM, standard formats, minimum elements, automation support, and the processes involved in generating, validating, distributing, and consuming SBOMs.

> **But for whom these guidelines are intended for?**

According to CERT-In, the following entities are the primary audience for these guidelines:

- **Government departments and organizations**
- **Public sector organizations**
- **Essential services organizations**, including sectors such as energy, telecommunications, transportation, and healthcare
- **Organizations involved in software exports and the software services industry**

The guidelines also describe three roles within the software supply chain:

- **Software Consumers:** Organizations that consume software applications for their operations.
- **Software Developers:** Organizations that develop customized software solutions.
- **System Integrators and Software Resellers:** Organizations that distribute software products and provide additional services such as customization, integration, support, and training.

In other words, the guidelines consider the responsibilities of organizations across the software supply chain, rather than focusing only on the teams that develop software.

Now that we understand the scope of the CERT-In guidelines and the organizations they address, let's look at the SBOM requirements defined in the document and how they can be evaluated.

## CERT-In SBOM Requirements

The CERT-In guidelines define 21 data fields and six areas covering practices and processes. The current `sbomqs` CERT-In profile evaluates **15 criteria**, consisting of 14 data fields and the **Known Unknowns** practice. The remaining requirements are included in the profile for visibility but do not contribute to the score.

The following sections explain each evaluated criterion, its purpose, how `sbomqs` interprets and evaluates it, and how the information can be represented in SPDX and CycloneDX.

### SBOM-Level Required Fields

### 1. Author of SBOM Data

**CERT-In Requirement:**

> "The name of the entity that creates the SBOM data for this component."

**Understanding the Requirement:**

This field identifies the entity responsible for creating the SBOM data. It is associated with the SBOM itself rather than being ordinary component metadata.

In practice, SBOMs can be generated automatically by tools, manually by individuals, or maintained by organizations. Identifying the author helps establish accountability and makes it easier to trace the source of the information when an SBOM needs to be reviewed or corrected.

**sbomqs Interpretation:**

`sbomqs` treats this as a document-level field and accepts **Tool, Person, or Organization** as valid author information. An empty or missing author is considered non-compliant by the profile.

**SBOM Mappings:**

- **SPDX v2.3+:**
  - `creationInfo.creators[]` — `Organization:`, `Person:`, or `Tool:`
- **SPDX v3.0.1+:**
  - `CreationInfo.createdBy[]` → `Organization` / `Person`
  - `CreationInfo.createdUsing[]` → `Tool`
- **CycloneDX v1.4+:**
  - `metadata.authors[]`
  - `metadata.tools[].name` / `metadata.tools[].version`

### 2. Timestamp

**CERT-In Requirement:**

> "Record of the date and time of the SBOM data assembly."

**Understanding the Requirement:**

The timestamp records when the SBOM data was assembled. This is important because software components and their associated vulnerability information can change over time.

For example, when a new vulnerability is disclosed, security teams need to know which version of an SBOM they are examining and when that inventory was generated. A timestamp helps correlate the SBOM with vulnerability information and other security records available at that point in time.

**sbomqs Interpretation:**

`sbomqs` treats this as a document-level field and checks whether the SBOM records a valid generation timestamp. Missing or invalid timestamps are considered non-compliant.

**SBOM Mappings:**

- **SPDX v2.3+:**
  - `creationInfo.created`
- **SPDX v3.0.1+:**
  - `CreationInfo.created`
- **CycloneDX v1.4+:**
  - `metadata.timestamp`

### Component-Level Required Fields

### 3. Component Name

**CERT-In Requirement:**

> "The name of the software component or library included in the SBOM."

**Understanding the Requirement:**

The component name is one of the most fundamental pieces of information in an SBOM. It identifies the software component being described and helps consumers understand what is included in a software product.

Without a meaningful component name, it becomes difficult to correlate an SBOM entry with package repositories, vulnerability databases, license information, or other software inventories.

**sbomqs Interpretation:**

`sbomqs` checks that every component has a non-empty name. The name should identify the component and, where possible, match the package name published in its upstream repository.

**SBOM Mappings:**

- **SPDX v2.3+:**
  - `packages[].name`
- **SPDX v3.0.1+:**
  - `software_Package.name`
- **CycloneDX v1.4+:**
  - `components[].name`

### 4. Component Version

**CERT-In Requirement:**

> "The version number or identifier of the software component."

**Understanding the Requirement:**

Component versions are essential for identifying which releases of a component are included in a software product.

Vulnerability information is often version-specific. For example, a vulnerability may affect version `1.2.3` of a library but not version `1.2.4`. Without version information, consumers may not be able to determine whether a particular component instance is affected.

**sbomqs Interpretation:**

`sbomqs` checks that every component declares a non-empty version. It accepts semantic versions as well as other valid version identifiers, such as commit hashes and build numbers.

**SBOM Mappings:**

- **SPDX v2.3+:**
  - `packages[].versionInfo`
- **SPDX v3.0.1+:**
  - `software_Package.software_packageVersion`
- **CycloneDX v1.4+:**
  - `components[].version`

### 5. Component Description

**CERT-In Requirement:**

> "A brief description or summary of the functionality and purpose of the software component."

**Understanding the Requirement:**

A component description provides additional context about what a component does and why it is included in the software product.

Names and versions help identify components, but they do not always explain their purpose. A meaningful description makes the SBOM easier to understand, particularly when it contains many third-party libraries and dependencies.

**sbomqs Interpretation:**

`sbomqs` checks that every component has a non-empty description. Placeholder values such as `N/A` or `No description` do not provide meaningful information and are not considered acceptable descriptions.

**SBOM Mappings:**

- **SPDX v2.3+:**
  - `packages[].summary` (primary)
  - `packages[].description` (fallback)
- **SPDX v3.0.1+:**
  - `software_Package.summary` (primary)
  - `software_Package.description` (fallback)
- **CycloneDX v1.4+:**
  - `components[].description`

### 6. Component Supplier

**CERT-In Requirement:**

> "The entity or organization that supplied the software component, such as a vendor, third-party supplier, or open-source project."

**Understanding the Requirement:**

Supplier information identifies the entity that provided the component. This is particularly useful when an organization uses software from multiple vendors, open-source projects, and third-party suppliers.

It also helps distinguish the supplier from the original creator of a component.

**sbomqs Interpretation:**

`sbomqs` checks the `supplier` field and requires it to contain a name or valid email address. It does not fall back to `originator` or `manufacturer`.

This distinction is important because supplier and originator do not necessarily represent the same entity.

> **Note:** In SPDX, `supplier` identifies the entity that supplied the package, whereas `originator` identifies the entity that originally created it. These fields should not be treated as interchangeable.

**SBOM Mappings:**

- **SPDX v2.3+:**
  - `packages[].supplier` — `Person:` or `Organization:` with a name or email
- **SPDX v3.0.1+:**
  - `software_Package.suppliedBy` → `Organization` / `Person`
- **CycloneDX v1.4+:**
  - `components[].supplier.name`
  - `components[].supplier.contact.email`

### 7. Component License

**CERT-In Requirement:**

> "The license under which the software component is distributed, including details such as the license type, terms, and restrictions."

**Understanding the Requirement:**

License information helps organizations understand the licensing obligations associated with the components they use.

This is especially important when software products combine proprietary components with open-source dependencies. Knowing the applicable licenses allows organizations to assess potential obligations and identify licensing conflicts.

**sbomqs Interpretation:**

`sbomqs` checks whether a component declares its license. For SPDX, it checks `licenseConcluded` first and then falls back to `licenseDeclared`. For CycloneDX, it evaluates the component's `licenses[]` information.

Empty, ambiguous, or invalid license values are not considered sufficient.

**SBOM Mappings:**

- **SPDX v2.3+:**
  - `packages[].licenseConcluded` (primary)
  - `packages[].licenseDeclared` (fallback)
- **SPDX v3.0.1+:**
  - `Relationship` with `relationshipType: hasConcludedLicense` (primary)
  - `Relationship` with `relationshipType: hasDeclaredLicense` (fallback)
- **CycloneDX v1.4+:**
  - `components[].licenses[]` with `license.id` or `license.name`
  - `components[].licenses[].expression`

### 8. Component Dependencies

**CERT-In Requirement:**

> "Any other software components or libraries that the current component depends on, including their names and versions."

**Understanding the Requirement:**

Dependencies describe the relationships between components within a software product. A software component may directly depend on another library, which may itself depend on several additional components.

Representing these relationships is important because a flat inventory of components does not provide enough information to understand how they are connected.

**sbomqs Interpretation:**

`sbomqs` evaluates the structural integrity of the dependency graph. It checks whether dependency relationships are declared, whether their references resolve to components in the SBOM, and whether components are reachable from the primary component.

It is important to understand that structural integrity does not guarantee that every real-world dependency has been discovered. That depends on the scanner or generator used to create the SBOM.

**SBOM Mappings:**

- **SPDX v2.3+:**
  - `relationships[]` with relationship types such as `DEPENDS_ON`, `CONTAINS`, and `DESCRIBES`
- **SPDX v3.0.1+:**
  - `Relationship` with `relationshipType: dependsOn`, `contains`, or `describes`
- **CycloneDX v1.4+:**
  - `dependencies[]` graph with `ref` and `dependsOn[]`

### 9. Known Unknowns (Completeness)

**CERT-In Requirement (under Practices and Processes):**

> "Known Unknowns"

**Understanding the Requirement:**

An SBOM should not create a false impression that every component and dependency has been identified when the producer knows that some information is missing.

The Known Unknowns practice is about explicitly communicating the completeness of the SBOM. If the dependency information is incomplete, consumers should be able to understand that limitation rather than assuming the inventory is exhaustive.

This is particularly important when an SBOM is generated using automated tools that may not be able to discover every component or dependency.

**sbomqs Interpretation:**

`sbomqs` evaluates whether the SBOM contains an explicit completeness declaration. It distinguishes between a complete dependency inventory, an incomplete inventory, and an unknown or unasserted state.

The intention is to encourage producers to communicate known gaps instead of silently presenting a partial dependency graph as exhaustive.

> **Important limitation:** SPDX 2.3 does not provide a standard field for expressing dependency graph completeness in the same way as SPDX 3.0 or CycloneDX. Consequently, `sbomqs` marks this criterion as ignored for SPDX 2.3 because it cannot be evaluated using a native field in that format.

**SBOM Mappings:**

- **SPDX v3.0.1+:**
  - `Relationship.completeness`: `complete`, `incomplete`, or `noAssertion`
- **CycloneDX v1.4+:**
  - `compositions[].aggregate`: `complete`, `incomplete`, or `unknown`
- **SPDX v2.3+:**
  - No equivalent native completeness field evaluated by the profile.

### 10. Checksums or Hashes

**CERT-In Requirement:**

> "Cryptographic checksums or hashes of the software component files to ensure integrity and authenticity."

**Understanding the Requirement:**

Checksums and cryptographic hashes help verify the integrity of software components. They allow consumers to compare the hash of a component with the expected value and identify whether the artifact has changed.

This is especially useful when software components are distributed through multiple sources or pass through different stages of the software supply chain.

**sbomqs Interpretation:**

`sbomqs` checks whether a component has a cryptographic hash and evaluates the strength of the hash algorithm.

The CERT-In scoring profile accepts SHA-256 and stronger algorithms, while flagging weaker algorithms such as MD5 and SHA-1.

**SBOM Mappings:**

- **SPDX v2.3+:**
  - `packages[].checksums[]` with `algorithm` and `checksumValue`
- **SPDX v3.0.1+:**
  - `software_File.verifiedUsing[]` / `software_Package.verifiedUsing[]` with `Hash` elements
- **CycloneDX v1.4+:**
  - `components[].hashes[]` with `alg` and `content`

### 11. Executable Property

**CERT-In Requirement:**

> "Attributes indicating whether a component within an SBOM can be executed."

**Understanding the Requirement:**

The executable property describes whether a component can be executed. This helps provide additional context about the nature of the component and its distribution artifact.

For example, an executable binary and a library that is consumed by another application may have different characteristics. Recording this property helps consumers better understand the software components included in the SBOM.

**sbomqs Interpretation:**

`sbomqs` checks whether the executable or non-executable status of a component's distribution artifact has been declared.

An important distinction is that an explicit negative declaration (non-executable) is different from having no declaration at all. If a component has a filename but no executable status is declared, the profile treats it as not declared rather than assuming that it is non-executable.

**Logical Component Handling:** In the current `sbomqs` evaluation, a component without a filename is treated as a logical component and is exempt from the executable, archive, and structured property checks. This is an evaluation behaviour and should not be confused with an explicit exemption stated in the CERT-In guidelines.

**SBOM Mappings:**

- **SPDX v2.3+:**
  - No direct equivalent; may be inferred from `files[].fileTypes[]` or package metadata.
- **SPDX v3.0.1+:**
  - `software_File.additionalPurpose`: `executable`
- **CycloneDX v1.4+:**
  - Component `properties[]` or component-type information, depending on the representation used.

### 12. Archive Property

**CERT-In Requirement:**

> "Characteristics denoting if a component within an SBOM is stored as an archive or compressed file."

**Understanding the Requirement:**

The archive property indicates whether a component is stored as an archive or compressed file.

For example, a software package distributed as a `.zip`, `.tar.gz`, or `.jar` file may have archive characteristics. This information helps consumers understand the form in which a component is distributed.

**sbomqs Interpretation:**

`sbomqs` checks whether the component's distribution artifact is explicitly declared as an archive or as a non-archive.

The absence of an archive declaration is treated as a missing declaration, not as an explicit declaration that the component is not an archive.

**Logical Component Handling:** As described under the executable property, `sbomqs` exempts logical components without a filename from this check.

**SBOM Mappings:**

- **SPDX v2.3+:**
  - No direct equivalent.
- **SPDX v3.0.1+:**
  - `software_File.additionalPurpose`: `archive`
- **CycloneDX v1.4+:**
  - Component `properties[]` or component-type information, depending on the representation used.

### 13. Structured Property

**CERT-In Requirement:**

> "Descriptors defining the organized format of data within a component listed in an SBOM."

**Understanding the Requirement:**

The structured property describes whether a component contains data organized in a structured format.

For example, container images and other artifacts with defined data structures may have this property. Recording it provides consumers with additional information about the characteristics of the component.

**sbomqs Interpretation:**

`sbomqs` checks whether the structured or unstructured status of a component's distribution artifact has been explicitly declared.

As with the executable and archive properties, the absence of a declaration is not treated as an explicit negative declaration.

> **Note:** The SPDX 3.0 representation distinguishes between different purposes. In the mapping used by `sbomqs`, `container` is treated as structured, whereas `firmware` is treated as unstructured.

**Logical Component Handling:** Logical components without a filename are exempt from this check in the current `sbomqs` evaluation.

**SBOM Mappings:**

- **SPDX v2.3+:**
  - No direct equivalent.
- **SPDX v3.0.1+:**
  - `software_File.additionalPurpose`: `container` (structured); `firmware` (unstructured)
- **CycloneDX v1.4+:**
  - Component `properties[]` or component-type information, depending on the representation used.

### 14. Unique Identifier

**CERT-In Requirement:**

> "A unique identifier is a distinct code assigned to each software component, structured as 'pkg:supplier/OrganizationName/ComponentName@Version?qualifiers&subpath,' aiding in tracking ownership changes and version updates."

**Understanding the Requirement:**

A unique identifier helps distinguish one software component from another, even when components have similar names. It also makes it easier to correlate component information across different tools, repositories, and vulnerability databases.

**sbomqs Interpretation:**

`sbomqs` checks whether a component has at least one recognized unique identifier. It prefers PURL (Package URL) as the primary identifier but also accepts CPE and SWID identifiers.

**SBOM Mappings:**

- **SPDX v2.3+:**
  - `packages[].externalRefs[]` with `referenceCategory: PACKAGE-MANAGER` → PURL
  - `packages[].externalRefs[]` with `referenceCategory: SECURITY` → CPE
- **SPDX v3.0.1+:**
  - `software_Package.externalIdentifier` with `externalIdentifierType: packageUrl` → PURL
  - `software_Package.externalIdentifier` with `externalIdentifierType: cpe23` → CPE
- **CycloneDX v1.4+:**
  - `components[].purl` → PURL
  - `components[].cpe` → CPE
  - `components[].swid` → SWID

### 15. Component Comment

**CERT-In Requirement:**

> "Additional comments or notes that describe the software component, its characteristics, or usage context."

**Understanding the Requirement:**

Component comments provide additional information that may not be captured by the other standard SBOM fields. They can be used to describe a component's characteristics, provide context about its usage, or include other relevant notes.

This additional information can help consumers better understand individual components, particularly when the standard name, version, and description fields do not provide enough context.

**sbomqs Interpretation:**

`sbomqs` checks whether each component has a non-empty comment or note. For SPDX, it evaluates the per-package `comment` field.

CycloneDX does not define a standard per-component comment field, so this criterion is evaluated as not applicable for CycloneDX SBOMs.

**SBOM Mappings:**

- **SPDX v2.3+:**
  - `packages[].comment`
- **SPDX v3.0.1+:**
  - `software_Package.comment`
- **CycloneDX v1.4+:**
  - No standard per-component comment field; evaluated as N/A.
 

Now we have covered the SBOM requirements defined by CERT-In, the next step is to understand how these requirements can be evaluated in practice. Let's look at how sbomqs implements the CERT-In profile and assesses an SBOM against the criteria it supports.

## Evaluating SBOM against CERT-In Guidelines using sbomqs...

As we have just now looked at the data fields covered by the CERT-In guidelines, how they can be represented in SPDX and CycloneDX, and which requirements are evaluated by the current `sbomqs` profile.

The next natural question is:
> How do you actually check whether your SBOM contains the required information?

This is where [sbomqs](https://github.com/interlynk-io/sbomqs) comes in.

**sbomqs** is an open-source CLI tool that evaluates SBOMs after they are generated. It checks SBOM quality and supports profile-based evaluation against different frameworks, including CERT-In Technical Guidelines v2.0.

You can evaluate an SBOM against the CERT-In profile using a single command:

```bash
sbomqs score --profile certin testdata/certin/cdx/complete-valid.cdx.json
```

O/p:

```bash
SBOM Quality Score: 10.0/10.0	 Grade: A	Components: 2 	 EngineVersion: 8	File: testdata/certin/cdx/complete-valid.cdx.json


+--------------------------------+-------------------------+---------------------+--------------------------------+
|            PROFILE             |         FEATURE         |       STATUS        |              DESC              |
+--------------------------------+-------------------------+---------------------+--------------------------------+
| CERT-In Technical Guidelines   | comp_name               | 10.0/10.0           | name declared for all          |
| v2.0                           |                         |                     | components                     |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_version            | 10.0/10.0           | version declared for all       |
|                                |                         |                     | components                     |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_description        | 10.0/10.0           | description declared for all   |
|                                |                         |                     | components                     |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_supplier           | 10.0/10.0           | supplier declared for all      |
|                                |                         |                     | components                     |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_license            | 10.0/10.0           | license information (concluded |
|                                |                         |                     | or declared) declared for all  |
|                                |                         |                     | components                     |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_dependencies       | 10.0/10.0           | dependency relationships       |
|                                |                         |                     | declared for all components    |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_known_unknown      | 10.0/10.0           | Completeness declaration found |
|                                |                         |                     | in CycloneDX compositions      |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_hash               | 10.0/10.0           | cryptographic hash declared    |
|                                |                         |                     | for all components             |
+                                +-------------------------+---------------------+--------------------------------+
|                                | sbom_author             | 10.0/10.0           | 1 author(s): Test Author       |
|                                |                         |                     |                                |
+                                +-------------------------+---------------------+--------------------------------+
|                                | sbom_timestamp          | 10.0/10.0           | created 2024-01-01T00:00:00Z   |
|                                |                         |                     |                                |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_executable_prop    | 10.0/10.0           | 2/2: 1 executable, 1           |
|                                |                         |                     | non-executable (0 logical      |
|                                |                         |                     | exempt)                        |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_archive_prop       | 10.0/10.0           | 2/2: 1 archive, 1 no-archive   |
|                                |                         |                     | (0 logical exempt)             |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_structured_prop    | 10.0/10.0           | 2/2: 2 structured, 0           |
|                                |                         |                     | unstructured (0 logical        |
|                                |                         |                     | exempt)                        |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_uniq_id            | 10.0/10.0           | unique identifier declared for |
|                                |                         |                     | all components                 |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_comment            | N/A (not evaluated) | CycloneDX has no standard      |
|                                |                         |                     | per-component comment field    |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_origin             | N/A (not evaluated) | Not supported by               |
|                                |                         |                     | SPDX/CycloneDX — no standard   |
|                                |                         |                     | field for component origin     |
|                                |                         |                     | type                           |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_vulnerabilities    | N/A (not evaluated) | Not supported by               |
|                                |                         |                     | SPDX/CycloneDX — vulnerability |
|                                |                         |                     | data requires external CVE/VEX |
|                                |                         |                     | lookup                         |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_patch_status       | N/A (not evaluated) | Not supported by               |
|                                |                         |                     | SPDX/CycloneDX — patch status  |
|                                |                         |                     | is process metadata, not SBOM  |
|                                |                         |                     | content                        |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_release_date       | N/A (not evaluated) | Not supported by               |
|                                |                         |                     | SPDX/CycloneDX — no standard   |
|                                |                         |                     | field for component release    |
|                                |                         |                     | date                           |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_eol_date           | N/A (not evaluated) | Not supported by               |
|                                |                         |                     | SPDX/CycloneDX — no standard   |
|                                |                         |                     | field for end-of-life date     |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_criticality        | N/A (not evaluated) | Not supported by               |
|                                |                         |                     | SPDX/CycloneDX — criticality   |
|                                |                         |                     | is organizational              |
|                                |                         |                     | classification, not SBOM data  |
+                                +-------------------------+---------------------+--------------------------------+
|                                | comp_usage_restrictions | N/A (not evaluated) | Not supported by               |
|                                |                         |                     | SPDX/CycloneDX — usage         |
|                                |                         |                     | restrictions are governance    |
|                                |                         |                     | metadata, not SBOM content     |
+                                +-------------------------+---------------------+--------------------------------+
|                                | sbom_frequency          | N/A (not evaluated) | Not supported by               |
|                                |                         |                     | SPDX/CycloneDX — no standard   |
|                                |                         |                     | field for update frequency     |
+                                +-------------------------+---------------------+--------------------------------+
|                                | sbom_depth              | N/A (not evaluated) | Not supported by               |
|                                |                         |                     | SPDX/CycloneDX — dependency    |
|                                |                         |                     | depth is generator             |
|                                |                         |                     | configuration, not SBOM        |
|                                |                         |                     | content                        |
+                                +-------------------------+---------------------+--------------------------------+
|                                | sbom_distribution       | N/A (not evaluated) | Not supported by               |
|                                |                         |                     | SPDX/CycloneDX — distribution  |
|                                |                         |                     | and delivery are operational   |
|                                |                         |                     | procedures, not SBOM data      |
+                                +-------------------------+---------------------+--------------------------------+
|                                | sbom_access_control     | N/A (not evaluated) | Not supported by               |
|                                |                         |                     | SPDX/CycloneDX — access        |
|                                |                         |                     | control is governance          |
|                                |                         |                     | metadata, not SBOM content     |
+                                +-------------------------+---------------------+--------------------------------+
|                                | sbom_accommodation      | N/A (not evaluated) | Not supported by               |
|                                |                         |                     | SPDX/CycloneDX —               |
|                                |                         |                     | accommodation of mistakes is a |
|                                |                         |                     | process/policy attribute, not  |
|                                |                         |                     | SBOM data                      |
+--------------------------------+-------------------------+---------------------+--------------------------------+


Summary:
Required Fields   : 14/14 compliant (13 not evaluated â tool limitation)

Love to hear your feedback https://forms.gle/anFSspwrk7uSfD7Q6


```

The output provides:
- **Field-level evaluation:** Shows the status of each field included in the CERT-In profile.
- **Component-level coverage:** Indicates whether the required information is declared across the components in the SBOM.
- **Overall score:** Provides a consolidated view of the SBOM's quality against the selected profile.

For real-world SBOMs, the score will vary depending on how completely the generation tools capture component metadata and relationships.

For a more detailed evaluation, you can also run:

```bash
sbomqs compliance --certin your-sbom.spdx.json
```

This provides a per-component, per-field compliance breakdown with individual scores, making it easier to identify which components or fields need attention.

## CERT-In field summary table

The current `sbomqs` CERT-In profile evaluates 15 criteria: 14 data fields and the Known Unknowns practice. The following table summarizes these criteria, their level, and their corresponding location in the CERT-In guidelines.

| # | Criterion | Level | CERT-In Section | Score Impact |
|---|-----------|-------|-----------------|--------------|
| 1 | Component Name | Component | §4.2 #1 | Required |
| 2 | Component Version | Component | §4.2 #2 | Required |
| 3 | Component Description | Component | §4.2 #3 | Required |
| 4 | Component Supplier | Component | §4.2 #4 | Required |
| 5 | Component License | Component | §4.2 #5 | Required |
| 6 | Component Dependencies | Document + Component | §4.2 #7 | Required |
| 7 | Known Unknowns (Completeness) | Document + Component | Practices #3 | Required |
| 8 | Checksums or Hashes | Component | §4.2 #14 | Required |
| 9 | Author of SBOM Data | Document | §4.2 #16 | Required |
| 10 | Timestamp | Document | §4.2 #17 | Required |
| 11 | Executable Property | Component | §4.2 #18 | Required |
| 12 | Archive Property | Component | §4.2 #19 | Required |
| 13 | Structured Property | Component | §4.2 #20 | Required |
| 14 | Unique Identifier | Component | §4.2 #21 | Required |
| 15 | Component Comment | Component | §4.2 #15 | Required for SPDX; N/A for CycloneDX |


While the profile covers these 15 criteria, the CERT-In guidelines include additional data fields and practices that are not part of the current automated scoring. These requirements are still important for organizations aiming to address the guidelines more comprehensively.

## Fields and practices not evaluated by the sbomqs
The CERT-In guidelines go beyond the criteria evaluated by `sbomqs`. They also include additional data fields and organizational practices that are not currently covered by the profile's scoring.

The following table summarizes these requirements and explains why they are not included in the current automated evaluation.

| CERT-In Requirement | Why Not Evaluated by the Current Profile |
|---------------------|------------------------------------------|
| Component Origin (§4.2 #6) | No unambiguous standard mapping is currently used by the profile. |
| Vulnerabilities (§4.2 #8) | Requires vulnerability information and correlation with external security advisories or databases. |
| Patch Status (§4.2 #9) | Requires patch and update status information that may be maintained outside the SBOM. |
| Release Date (§4.2 #10) | No standard mapping is currently evaluated by the profile. |
| End-of-Life (EOL) Date (§4.2 #11) | No standard mapping is currently evaluated by the profile. |
| Criticality (§4.2 #12) | Often depends on the component's role and organizational risk assessment. |
| Usage Restrictions (§4.2 #13) | May require additional licensing, legal, or governance information. |
| Frequency (Practice) | Relates to the organization's SBOM generation and update process. |
| Depth (Practice) | Relates to the level of dependency information captured by the SBOM. |
| Distribution and Delivery (Practice) | Relates to how SBOMs are delivered and shared. |
| Access Control (Practice) | Requires organizational policies and access-control mechanisms. |
| Accommodation of Mistakes (Practice) | Relates to how organizations handle errors and corrections in SBOM data. |

These requirements should not be overlooked simply because they are outside the current profile's scoring scope. Organizations still need to address them through their SBOM generation and maintenance processes, vulnerability management practices, secure distribution mechanisms, and governance frameworks.

This distinction is important: **a successful `sbomqs` profile evaluation does not, by itself, establish complete conformity with every aspect of the CERT-In guidelines.** It evaluates the criteria implemented in the profile and provides a useful way to assess the quality of those parts of an SBOM.

## Comparison with SEBI CSCRF and Other Profiles

Now that we have explored the CERT-In requirements and their evaluation through `sbomqs`, let's put the framework into perspective by comparing it with the other SBOM frameworks covered in this series.

| Aspect | CERT-In v2.0 | SEBI CSCRF | BSI TR-03183-2 v2.1 | NTIA Minimum Elements |
|--------|-------------|------------|---------------------|----------------------|
| Origin | India (CERT-In) | India (SEBI) | Germany (BSI) | USA (NTIA / CISA) |
| Focus | Government, public sector, essential services, software exports and services | Financial sector | General software supply chain | Minimum baseline for software transparency |
| Criteria evaluated by the profiles | 15 (14 data fields + Known Unknowns) | 5 | 20 | 7 |
| Component properties | Executable, archive, structured | No equivalent set | Filename, executable, archive, structured | No equivalent set |
| Component comments | Evaluated for SPDX; N/A for CycloneDX | Not evaluated by the profile | Not evaluated by the profile | Not evaluated by the profile |
| Unique identifiers | PURL, CPE, SWID accepted by the profile | Not required by the profile | PURL, CPE | PURL, CPE, SWID |
| Known Unknowns | Evaluated by the profile | Required | Required | Not required |
| Document-level fields | Author, timestamp | Not required by the profile | Creator, timestamp, URI | Author, timestamp |

**Note:** The counts in this table refer to the criteria evaluated by the respective `sbomqs` profiles, not necessarily the total number of requirements in the source frameworks. For CERT-In, the 15 criteria consist of 14 data fields and the Known Unknowns practice. The frameworks also differ in scope, terminology, and how their requirements are represented in SBOM formats.

## Conclusion and What's Next

In this post, we explored **CERT-In Technical Guidelines v2.0**, which provide guidance for improving software supply chain transparency and security across government departments, public sector organizations, essential services, and organizations involved in software exports and software services.

We started with the motivation behind SBOM adoption: gaining visibility into the components that make up software products, understanding their dependencies, and improving how organizations identify and respond to software supply chain risks.

We then explored CERT-In's 21 data fields and six areas of practices and processes. From these requirements, we examined the 14 data fields and the Known Unknowns practice evaluated by the current `sbomqs` profile. These cover everything from basic component information, such as name, version, supplier, and license, to additional properties such as executable, archive, structured, and unique identifiers.

We also looked at how these requirements map to SPDX and CycloneDX, how `sbomqs` interprets and evaluates the supported criteria, and where the current profile has limitations.

One important takeaway is that **evaluating an SBOM against a profile is only one part of addressing an SBOM framework**. A profile score can help identify gaps in the SBOM data it evaluates, but organizations must also establish processes for maintaining SBOM accuracy, communicating known gaps, managing vulnerabilities, and securely sharing SBOM information with the right stakeholders.

This concludes our SBOM compliance series covering **NTIA (USA)**, **FSCT**, **BSI v1.1 and v2.0 (Germany)**, **SEBI CSCRF (India)**, and **CERT-In v2.0 (India)**.

If there is another SBOM compliance framework you would like us to cover, let us know.

## Resources

- CERT-In Technical Guidelines on SBOM, Version 2.0 (09.07.2025) — Official CERT-In document
- [sbomqs GitHub](https://github.com/interlynk-io/sbomqs)
- [CERT-In Compliance Reference](https://sbom-insights.dev/reference/cert-in-compliance/)
- [SEBI CSCRF Compliance Reference](https://sbom-insights.dev/reference/sebi-cscrf-compliance/)
- [Part 1: NTIA Minimum Elements](https://sbom-insights.dev/posts/ntia-minimum-elements-2021-compliance/)
- [Part 2: FSCT](https://sbom-insights.dev/posts/fsct/)
- [Part 3: BSI TR-03183-2 v1.1](https://sbom-insights.dev/posts/bsi-tr-03183-v1.1-compliance/)
- [Part 4: BSI TR-03183-2 v2.0](https://sbom-insights.dev/posts/bsi-tr-03183-v2.0-compliance/)
- [Part 5: SEBI CSCRF](https://sbom-insights.dev/posts/sebi-cscrf-compliance/)
