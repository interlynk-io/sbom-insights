+++
date = '2026-12-17T10:00:00+05:30'
draft = false
title = 'SBOM Compliance Series (Part 6): Understanding CERT-In Technical Guidelines v2.0, 🇮🇳 India Compliance'
categories = ['SBOM', 'Compliance', 'CERT-In']
tags = ['SBOM', 'quality', 'scoring', 'compliance', 'cert-in', 'india', 'government', 'cyber-security']
author = 'Vivek Sahu'
description = 'Understand CERT-In Technical Guidelines v2.0 SBOM compliance for India. Learn the 14 scored and 13 ignored fields, why they exist, and how to validate your SBOM using sbomqs.'
+++

## Overview

This is the sixth part of our SBOM compliance series. In the [previous post](https://sbom-insights.dev/posts/sebi-cscrf-compliance/), we discussed [**SEBI CSCRF**](https://sbom-insights.dev/posts/sebi-cscrf-compliance/), India's SBOM-related requirements for the financial sector.

In this post, we turn our attention to **CERT-In Technical Guidelines, Version 2.0**, published by the Indian Computer Emergency Response Team. The guidelines provide technical recommendations for adopting SBOMs across software consumers, developers, system integrators, and software resellers, particularly in government, public sector, essential services, and organizations involved in software exports and software services.

Let's explore what the guidelines cover, how their requirements map to existing SBOM formats, and how you can evaluate an SBOM using `sbomqs`.

## Context

🇮🇳 The **Indian Computer Emergency Response Team (CERT-In)**, operating under the Ministry of Electronics and Information Technology (MeitY), published its **Technical Guidelines on SBOM, Version 2.0**, on **09.07.2025**.

The document provides guidance on improving software supply chain transparency and security through the adoption of Software Bills of Materials (SBOMs). It covers the SBOM ecosystem, different levels of SBOM, standard formats, minimum elements, automation support, and the processes involved in generating, validating, distributing, and consuming SBOMs.

CERT-In identifies the following entities as the primary audience for these guidelines:

- **Government departments and organizations**
- **Public sector organizations**
- **Essential services organizations**, including sectors such as energy, telecommunications, transportation, and healthcare
- **Organizations involved in software exports and the software services industry**

The guidelines also describe three roles within the software supply chain:

- **Software Consumers:** Organizations that acquire software applications for their operations.
- **Software Developers:** Organizations that develop customized software solutions.
- **System Integrators and Software Resellers:** Organizations that distribute software products and provide additional services such as customization, integration, support, and training.

In other words, the guidelines consider the responsibilities of organizations across the software supply chain, rather than focusing only on the teams that develop software.

**Why does this matter?** Software products increasingly depend on third-party libraries, open-source packages, and other external components. Without visibility into these components and their dependencies, organizations may struggle to identify vulnerabilities, assess supply chain risks, and respond effectively to security incidents.

An SBOM provides this visibility by maintaining an inventory of the components that make up a software product. It helps organizations understand what they are using, identify potential risks, and make better-informed security decisions.

## What makes CERT-In different from SEBI and global frameworks?

CERT-In takes a comprehensive approach to SBOM adoption. Its guidelines define **21 data fields** under Section 4.2, along with **six areas of practices and processes** that organizations should consider when establishing their SBOM operations.

Compared with the more focused SEBI CSCRF requirements, CERT-In covers a broader set of component metadata and organizational practices.

Here are some aspects that stand out.

**Component property awareness.** CERT-In explicitly includes three component properties: **executable, archive, and structured**. These properties help describe the characteristics of software components and their distribution artifacts. For example, an executable file, a compressed package, and an artifact containing structured data have different characteristics that may be relevant when understanding a software component.

**Document-level and component-level information.** The guidelines cover information associated with individual components, such as name, version, supplier, license, and checksums. They also include information about the SBOM itself, such as its author and timestamp. This distinction is important because an SBOM needs to identify both the components it describes and the information used to establish its provenance.

**Unique identifiers.** CERT-In includes a dedicated field for uniquely identifying software components. It provides an example structure:

`pkg:supplier/OrganizationName/ComponentName@Version?qualifiers&subpath`

This highlights the importance of consistent component identification, particularly when tracking components across different software products, versions, and supply chain sources. Package URLs (PURLs) are one commonly used approach for uniquely identifying software packages, although the example in the guideline should not be confused with a complete PURL specification.

**Beyond the SBOM data fields.** CERT-In also addresses information and processes that extend beyond basic component inventory. These include vulnerability tracking, patch status, component criticality, usage restrictions, distribution, access control, and the handling of incomplete information. Not all of these are directly evaluated by the current `sbomqs` CERT-In profile. We will distinguish between the requirements evaluated by the profile and those that organizations need to address through other processes.

With that distinction in mind, let's look at the fields evaluated by `sbomqs` and how they map to SPDX and CycloneDX.

## CERT-In Scored Fields

The CERT-In guidelines define 21 data fields. However, the current `sbomqs` CERT-In profile evaluates a subset of these fields, together with the **Known Unknowns** practice.

The following sections explain each of the 14 fields evaluated by the profile, why the information matters, and how it can be represented in SPDX and CycloneDX.

### SBOM-Level Required Fields

#### 1. Author of SBOM Data

Official definition:

> "The name of the entity that creates the SBOM data for this component."

This field identifies the entity responsible for creating the SBOM data. It is associated with the SBOM itself rather than being ordinary component metadata.

In practice, SBOMs can be generated automatically by tools, manually by individuals, or maintained by organizations. Identifying the author helps establish accountability and makes it easier to trace the source of the information when an SBOM needs to be reviewed or corrected.

`sbomqs` accepts **Tool, Person, or Organization** as valid author information. An empty or missing author is treated as non-compliant by the profile.

Accepted values include:

- Tool name and version
- Person name and/or email
- Organization name and/or email

**SBOM Mapping:**

- SPDX v2.3+:
  - `creationInfo.creators[]` — `Organization:`, `Person:`, or `Tool:`

- SPDX v3.0.1+:
  - `CreationInfo.createdBy[]` → `Organization` / `Person`
  - `CreationInfo.createdUsing[]` → `Tool`

- CycloneDX v1.4+:
  - `metadata.authors[]`
  - `metadata.tools[].name` / `metadata.tools[].version`

#### 2. Timestamp

Official definition:

> "Record of the date and time of the SBOM data assembly."

The timestamp records when the SBOM data was assembled. This is important because software components and their associated vulnerability information can change over time.

For example, when a new vulnerability is disclosed, security teams need to know which version of an SBOM they are examining and when that inventory was generated. A timestamp helps correlate the SBOM with vulnerability information and other security records available at that point in time.

Accepted values: ISO 8601 / RFC 3339-compliant timestamp.

**SBOM Mapping:**

- SPDX v2.3+:
  - `creationInfo.created`

- SPDX v3.0.1+:
  - `CreationInfo.created`

- CycloneDX v1.4+:
  - `metadata.timestamp`

### Component-Level Required Fields

#### 3. Component Name

Official definition:

> "The name of the software component or library included in the SBOM."

The component name is one of the most fundamental pieces of information in an SBOM. It identifies the software component being described and helps consumers understand what is included in a software product.

Without a meaningful component name, it becomes difficult to correlate an SBOM entry with package repositories, vulnerability databases, license information, or other software inventories.

**SBOM Mapping:**

- SPDX v2.3+:
  - `packages[].name`

- SPDX v3.0.1+:
  - `software_Package.name`

- CycloneDX v1.4+:
  - `components[].name`

#### 4. Component Version

Official definition:

> "The version number or identifier of the software component."

Component versions are essential for identifying which releases of a component are included in a software product.

Vulnerability information is often version-specific. For example, a vulnerability may affect version `1.2.3` of a library but not version `1.2.4`. Without version information, consumers may not be able to determine whether a particular component instance is affected.

**SBOM Mapping:**

- SPDX v2.3+:
  - `packages[].versionInfo`

- SPDX v3.0.1+:
  - `software_Package.software_packageVersion`

- CycloneDX v1.4+:
  - `components[].version`

#### 5. Component Description

Official definition:

> "A brief description or summary of the functionality and purpose of the software component."

A component description provides additional context about what a component does and why it is included in the software product.

Names and versions help identify components, but they do not always explain their purpose. A meaningful description makes the SBOM easier to understand, particularly when it contains many third-party libraries and dependencies.

`sbomqs` checks for a non-empty description. Placeholder values such as `N/A` or `No description` do not provide useful component information and are rejected by the profile.

**SBOM Mapping:**

- SPDX v2.3+:
  - `packages[].summary` (primary)
  - `packages[].description` (fallback)

- SPDX v3.0.1+:
  - `software_Package.summary` (primary)
  - `software_Package.description` (fallback)

- CycloneDX v1.4+:
  - `components[].description`

#### 6. Component Supplier

Official definition:

> "The entity or organization that supplied the software component, such as a vendor, third-party supplier, or open-source project."

Supplier information identifies the entity that provided the component. This is particularly useful when an organization uses software from multiple vendors, open-source projects, and third-party suppliers.

It also helps distinguish the supplier from the original creator of a component.

`sbomqs` checks the `supplier` field and does not fall back to `originator` or `manufacturer`. The supplier information must include a name or a valid email address to satisfy the profile.

> **Note:** In SPDX, `supplier` and `originator` represent different concepts. The supplier identifies the entity that supplied the package, whereas the originator identifies the entity that originally created it. These fields should not be treated as interchangeable.

**SBOM Mapping:**

- SPDX v2.3+:
  - `packages[].supplier` — `Person:` or `Organization:` with a name or email

- SPDX v3.0.1+:
  - `software_Package.suppliedBy` → `Organization` / `Person`

- CycloneDX v1.4+:
  - `components[].supplier.name`
  - `components[].supplier.contact.email`

#### 7. Component License

Official definition:

> "The license under which the software component is distributed, including details such as the license type, terms, and restrictions."

License information helps organizations understand the licensing obligations associated with the components they use.

This is especially important when software products combine proprietary components with open-source dependencies. Knowing the applicable licenses allows organizations to assess potential obligations and identify licensing conflicts.

`sbomqs` checks the available license information. For SPDX, the profile checks `licenseConcluded` first and then `licenseDeclared`. For CycloneDX, it checks the `licenses[]` information.

**SBOM Mapping:**

- SPDX v2.3+:
  - `packages[].licenseConcluded` (primary)
  - `packages[].licenseDeclared` (fallback)

- SPDX v3.0.1+:
  - `Relationship` with `relationshipType: hasConcludedLicense`
  - `Relationship` with `relationshipType: hasDeclaredLicense` (fallback)

- CycloneDX v1.4+:
  - `components[].licenses[].license.id` or `license.name`
  - `components[].licenses[].expression`

#### 8. Component Dependencies

Official definition:

> "Any other software components or libraries that the current component depends on, including their names and versions."

Dependencies describe the relationships between components within a software product. A software component may directly depend on another library, which may itself depend on several additional components.

Representing these relationships is important because a flat inventory of components does not provide enough information to understand how they are connected.

This field helps evaluate whether the dependency relationships are represented in the SBOM and whether the components can be traced through the dependency graph.

**SBOM Mapping:**

- SPDX v2.3+:
  - `relationships[]` with relationship types such as `DEPENDS_ON`

- SPDX v3.0.1+:
  - `Relationship` with `relationshipType: dependsOn`

- CycloneDX v1.4+:
  - `dependencies[]` graph with `ref` and `dependsOn[]`

#### 9. Known Unknowns (Completeness)

Official definition (under Practices and Processes):

> "Known Unknowns"

An SBOM should not create a false impression that every component and dependency has been identified when the producer knows that some information is missing.

The Known Unknowns practice is about explicitly communicating the completeness of the SBOM. If the dependency information is incomplete, consumers should be able to understand that limitation rather than assuming the inventory is exhaustive.

This is particularly important when an SBOM is generated using automated tools that may not be able to discover every component or dependency.

**Important limitation:** SPDX 2.3 does not provide a standard field for expressing dependency graph completeness in the same way as SPDX 3.0 or CycloneDX. Consequently, `sbomqs` marks this field as **ignored for SPDX 2.3**.

**SBOM Mapping:**

- SPDX v3.0.1+:
  - `Relationship.completeness`: `"complete"`, `"incomplete"`, or `"noAssertion"`

- CycloneDX v1.4+:
  - `compositions[].aggregate`: `"complete"`, `"incomplete"`, or `"unknown"`

- SPDX v2.3+:
  - No equivalent native completeness field evaluated by the profile.

#### 10. Checksums or Hashes

Official definition:

> "Cryptographic checksums or hashes of the software component files to ensure integrity and authenticity."

Checksums and cryptographic hashes help verify the integrity of software components. They allow consumers to compare the hash of a component with the expected value and identify whether the artifact has changed.

This is especially useful when software components are distributed through multiple sources or pass through different stages of the software supply chain.

`sbomqs` checks whether a component has a cryptographic hash. Its current evaluation accepts SHA-256 and stronger algorithms, while flagging weaker algorithms such as MD5 and SHA-1.

**SBOM Mapping:**

- SPDX v2.3+:
  - `packages[].checksums[]` with `algorithm` and `checksumValue`

- SPDX v3.0.1+:
  - `software_File.verifiedUsing[]` / `software_Package.verifiedUsing[]` with `Hash` elements

- CycloneDX v1.4+:
  - `components[].hashes[]` with `alg` and `content`

#### 11. Executable Property

Official definition:

> "Attributes indicating whether a component within an SBOM can be executed."

The executable property describes whether a component can be executed. This helps provide additional context about the nature of the component and its distribution artifact.

For example, an executable binary and a library that is consumed by another application may have different characteristics. Recording this property helps consumers better understand the software components included in the SBOM.

In SPDX 3.0, this information can be represented using `software_File.additionalPurpose`. CycloneDX can represent additional component information through component properties.

> **Logical Component Handling:** In the current `sbomqs` evaluation, a component without a filename is treated as a logical component and is exempt from the executable, archive, and structured property checks. This is an evaluation behaviour and should not be confused with an explicit exemption stated in the CERT-In guidelines.

**SBOM Mapping:**

- SPDX v3.0.1+:
  - `software_File.additionalPurpose`: `executable`

- CycloneDX v1.4+:
  - Component `properties[]` or component-type information, depending on the representation used.

#### 12. Archive Property

Official definition:

> "Characteristics denoting if a component within an SBOM is stored as an archive or compressed file."

The archive property indicates whether a component is stored as an archive or compressed file.

For example, a software package distributed as a `.zip`, `.tar.gz`, or `.jar` file may have archive characteristics. This information helps consumers understand the form in which a component is distributed.

**Logical Component Handling:** As described under the executable property, `sbomqs` exempts logical components without a filename from this check.

**SBOM Mapping:**

- SPDX v3.0.1+:
  - `software_File.additionalPurpose`: `archive`

- CycloneDX v1.4+:
  - Component `properties[]` or component-type information, depending on the representation used.

#### 13. Structured Property

Official definition:

> "Descriptors defining the organized format of data within a component listed in an SBOM."

The structured property describes whether a component contains data organized in a structured format.

For example, configuration files and other artifacts with defined data structures may have this property. Recording it provides consumers with additional information about the characteristics of the component.

**Note:** The SPDX 3.0 representation distinguishes between different purposes. For example, `container` is treated as structured, whereas `firmware` is treated as unstructured in the mapping used here.

**Logical Component Handling:** As described earlier, logical components without a filename are exempt from this check in the current `sbomqs` evaluation.

**SBOM Mapping:**

- SPDX v3.0.1+:
  - `software_File.additionalPurpose`: `container` (structured); `firmware` (unstructured)

- CycloneDX v1.4+:
  - Component `properties[]` or component-type information, depending on the representation used.

#### 14. Unique Identifier

Official definition:

> "A unique identifier is a distinct code assigned to each software component, structured as 'pkg:supplier/OrganizationName/ComponentName@Version?qualifiers&subpath,' aiding in tracking ownership changes and version updates."

A unique identifier helps distinguish one software component from another, even when components have similar names. It also makes it easier to correlate component information across different tools, repositories, and vulnerability databases.

`sbomqs` checks for a unique identifier and prefers PURL as the primary identifier. It also accepts CPE and SWID identifiers.

**SBOM Mapping:**

- SPDX v2.3+:
  - `packages[].externalRefs[]` with `referenceCategory: PACKAGE-MANAGER` → PURL
  - `packages[].externalRefs[]` with `referenceCategory: SECURITY` → CPE

- SPDX v3.0.1+:
  - `software_Package.externalIdentifier` with `externalIdentifierType: packageUrl` → PURL
  - `software_Package.externalIdentifier` with `externalIdentifierType: cpe23` → CPE

- CycloneDX v1.4+:
  - `components[].purl` → PURL
  - `components[].cpe` → CPE

## CERT-In Field Summary Table

We have now covered the 14 fields evaluated by the current `sbomqs` CERT-In profile. The following table brings them together and distinguishes their level and location in the CERT-In document.

| # | Field | Level | CERT-In Section | Score Impact |
|---|-------|-------|-----------------|--------------|
| 1 | Component Name | Component | §4.2 #1 | Required |
| 2 | Component Version | Component | §4.2 #2 | Required |
| 3 | Component Description | Component | §4.2 #3 | Required |
| 4 | Component Supplier | Component | §4.2 #4 | Required |
| 5 | Component License | Component | §4.2 #5 | Required |
| 6 | Component Dependencies | Document + Component | §4.2 #7 | Required |
| 7 | Known Unknowns | Document + Component | Practices #3 | Required |
| 8 | Checksums or Hashes | Component | §4.2 #14 | Required |
| 9 | Author of SBOM Data | Document | §4.2 #16 | Required |
| 10 | Timestamp | Document | §4.2 #17 | Required |
| 11 | Executable Property | Component | §4.2 #18 | Required |
| 12 | Archive Property | Component | §4.2 #19 | Required |
| 13 | Structured Property | Component | §4.2 #20 | Required |
| 14 | Unique Identifier | Component | §4.2 #21 | Required |

## Fields and Practices Not Evaluated by the Current Profile

The CERT-In guidelines go beyond the 14 fields evaluated by `sbomqs`. They also include additional data fields and organizational practices that are not currently covered by this profile.

The following table summarizes these areas and explains why they are not included in the current automated evaluation.

| CERT-In Requirement | Why Not Evaluated by the Current Profile |
|---------------------|------------------------------------------|
| Component Origin (§4.2 #6) | No unambiguous standard mapping is currently used by the profile. |
| Vulnerabilities (§4.2 #8) | Requires vulnerability information and correlation with external security advisories or databases. |
| Patch Status (§4.2 #9) | Requires patch and update status information that may be maintained outside the SBOM. |
| Release Date (§4.2 #10) | No standard mapping is currently evaluated by the profile. |
| End-of-Life (EOL) Date (§4.2 #11) | No standard mapping is currently evaluated by the profile. |
| Criticality (§4.2 #12) | Often depends on the component's role and organizational risk assessment. |
| Usage Restrictions (§4.2 #13) | May require additional licensing, legal, or governance information. |
| Comments or Notes (§4.2 #15) | No common per-component mapping is currently evaluated by the profile across the supported formats. |
| Frequency (Practice) | Relates to the organization's SBOM generation and update process. |
| Depth (Practice) | Relates to the level of dependency information captured by the SBOM. |
| Distribution and Delivery (Practice) | Relates to how SBOMs are delivered and shared. |
| Access Control (Practice) | Requires organizational policies and access-control mechanisms. |
| Accommodation of Mistakes (Practice) | Relates to how organizations handle errors and corrections in SBOM data. |

These requirements should not be overlooked simply because they are outside the current profile's scoring scope. Organizations still need to address them through their SBOM generation and maintenance processes, vulnerability management practices, secure distribution mechanisms, and governance frameworks.

This distinction is important: **a successful `sbomqs` profile evaluation does not, by itself, establish complete conformity with every aspect of the CERT-In guidelines.** It evaluates the fields implemented in the profile and provides a useful way to assess the quality of those parts of an SBOM.

## How to Evaluate Your SBOM Against CERT-In Technical Guidelines

We have now looked at the data fields covered by the CERT-In guidelines, how they can be represented in SPDX and CycloneDX, and which requirements are evaluated by the current `sbomqs` profile.

The next natural question is:

> How do you actually check whether your SBOM contains the required information?

This is where [sbomqs](https://github.com/interlynk-io/sbomqs) comes in.

**sbomqs** is an open-source CLI tool that evaluates SBOMs after they are generated. It checks SBOM quality and supports profile-based evaluation against different frameworks, including CERT-In Technical Guidelines v2.0.

You can evaluate an SBOM against the CERT-In profile using a single command:

```bash
sbomqs score --profile cert-in your-sbom.spdx.json
```

For example:

```bash
sbomqs score --profile cert-in complete-valid.spdx23.json

SBOM Quality Score: 10.0/10.0     Grade: A    Components: 2      EngineVersion: 6    File: complete-valid.spdx23.json


+------------------------+-------------------------+------------------------+--------------------------------+
|        PROFILE         |         FEATURE         |         STATUS         |              DESC              |
+------------------------+-------------------------+------------------------+--------------------------------+
| CERT-In Guidelines     | comp_name               | 10.0/10.0              | component name declared for    |
|                        |                         |                        | all components                 |
+                        +-------------------------+------------------------+--------------------------------+
|                        | comp_version            | 10.0/10.0              | component version declared for |
|                        |                         |                        | all components                 |
+                        +-------------------------+------------------------+--------------------------------+
|                        | comp_description        | 10.0/10.0              | component description declared |
|                        |                         |                        | for all components             |
+                        +-------------------------+------------------------+--------------------------------+
|                        | comp_supplier           | 10.0/10.0              | supplier name declared for all |
|                        |                         |                        | components                     |
+                        +-------------------------+------------------------+--------------------------------+
|                        | comp_license            | 10.0/10.0              | license information declared  |
|                        |                         |                        | for all components             |
+                        +-------------------------+------------------------+--------------------------------+
|                        | comp_dependencies       | 10.0/10.0              | dependency relationships       |
|                        |                         |                        | declared for all components    |
+                        +-------------------------+------------------------+--------------------------------+
|                        | comp_known_unknown      | 10.0/10.0              | completeness declaration found |
|                        |                         |                        | in SPDX 3.0 relationships      |
+                        +-------------------------+------------------------+--------------------------------+
|                        | comp_hash               | 10.0/10.0              | cryptographic hash declared    |
|                        |                         |                        | for all components             |
+                        +-------------------------+------------------------+--------------------------------+
|                        | sbom_author             | 10.0/10.0              | SBOM author declared           |
+                        +-------------------------+------------------------+--------------------------------+
|                        | sbom_timestamp          | 10.0/10.0              | SBOM creation timestamp        |
+                        +-------------------------+------------------------+--------------------------------+
|                        | comp_executable_prop    | 10.0/10.0              | executable property declared   |
|                        |                         |                        | for all components             |
+                        +-------------------------+------------------------+--------------------------------+
|                        | comp_archive_prop       | 10.0/10.0              | archive property declared for  |
|                        |                         |                        | all components                 |
+                        +-------------------------+------------------------+--------------------------------+
|                        | comp_structured_prop    | 10.0/10.0              | structured property declared   |
|                        |                         |                        | for all components             |
+                        +-------------------------+------------------------+--------------------------------+
|                        | comp_uniq_id            | 10.0/10.0              | unique identifier declared for |
|                        |                         |                        | all components                 |
+------------------------+-------------------------+------------------------+--------------------------------+

Summary:
Required Fields : 14/14 compliant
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

## Comparison with SEBI CSCRF and Other Profiles

Now that we have explored the CERT-In requirements and their evaluation through `sbomqs`, let's put the framework into perspective by comparing it with the other SBOM frameworks covered in this series.

| Aspect | CERT-In v2.0 | SEBI CSCRF | BSI TR-03183-2 v2.1 | NTIA Minimum Elements |
|--------|-------------|------------|---------------------|----------------------|
| Origin | India (CERT-In) | India (SEBI) | Germany (BSI) | USA (NTIA / CISA) |
| Focus | Government, public sector, essential services, software exports and services | Financial sector | General software supply chain | Minimum baseline for software transparency |
| Fields evaluated by the profiles | 14 | 5 | 20 | 7 |
| Component properties | Executable, archive, structured | No equivalent set | Filename, executable, archive, structured | No equivalent set |
| Unique identifiers | PURL, CPE, SWID accepted by the profile | Not required by the profile | PURL, CPE | PURL, CPE, SWID |
| Known Unknowns | Evaluated by the profile | Required | Required | Not required |
| Document-level fields | Author, timestamp | Not required by the profile | Creator, timestamp, URI | Author, timestamp |

**Note:** The field counts in this table refer to the fields evaluated by the respective profiles, not necessarily the total number of requirements in the source frameworks. The frameworks also differ in scope, terminology, and how their requirements are represented in SBOM formats.

## Conclusion and What's Next

In this post, we explored **CERT-In Technical Guidelines v2.0**, which provide guidance for improving software supply chain transparency and security across government, public sector, essential services, and organizations involved in software exports and software services.

We started with the motivation behind SBOM adoption: gaining visibility into the components that make up software products, understanding their dependencies, and improving how organizations identify and respond to software supply chain risks.

We then explored CERT-In's 21 data fields and six areas of practices and processes. From these, we examined the 14 fields evaluated by the current `sbomqs` profile, covering everything from basic component identity—name, version, supplier, and license—to additional properties such as executable, archive, structured, and unique identifiers.

We also looked at how these fields map to SPDX and CycloneDX, where the current profile has limitations, and how `sbomqs` can help evaluate an SBOM against the supported CERT-In requirements.

One important takeaway is that SBOM compliance goes beyond generating a document with component metadata. Organizations also need processes for maintaining SBOM accuracy, communicating known gaps, managing vulnerabilities, and securely sharing SBOM information with the right stakeholders.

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