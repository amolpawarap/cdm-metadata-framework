# Common Data Model (CDM) & Metadata Interface Framework

[![Architecture](https://img.shields.io/badge/Architecture-Enterprise%20Data-blue.svg)](#architecture-overview)
[![Schema](https://img.shields.io/badge/Schema-CDM%20Standard-green.svg)](#1-common-data-model-cdm--the-shared-language)
[![Metadata](https://img.shields.io/badge/Metadata-JSON%20Manifests-orange.svg)](#sample-json-manifest-snippets)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A **Common Data Model (CDM) and Metadata Interface Framework** is a standardized data architecture that combines a shared structural schema (the CDM) with a descriptive, machine-readable layer (the Metadata Interface) so different applications, databases, and APIs can exchange and understand data without custom point-to-point translations.

While the **CDM** defines *what* the data looks like, the **Metadata Interface Framework** defines *how* systems read, validate, govern, and move that data automatically.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [1. Common Data Model (CDM) — The Shared Language](#1-common-data-model-cdm--the-shared-language)
- [2. Metadata Interface Framework — The Rulebook & Automation Engine](#2-metadata-interface-framework--the-rulebook--automation-engine)
- [Comparison Matrix](#comparison-matrix)
- [Sample JSON Manifest Snippets](#sample-json-manifest-snippets)
  - [Entity Schema Definition (`Customer.cdm.json`)](#entity-schema-definition-customercdmjson)
  - [Manifest File (`default.manifest.cdm.json`)](#manifest-file-defaultmanifestcdmjson)
- [Real-World Enterprise Examples](#real-world-enterprise-examples)

---

## Architecture Overview

The diagram below illustrates how source systems map into a centralized CDM and how the Metadata Interface Framework orchestrates ingestion, governance, and consumption across downstream platforms.

```mermaid
flowchart LR
    subgraph Sources ["Source Systems"]
        CRM["CRM (Salesforce / Dynamics)"]
        ERP["ERP (SAP / NetSuite)"]
        API["External REST APIs"]
    end

    subgraph Core ["CDM & Metadata Interface Layer"]
        direction TB
        MIF["Metadata Interface Framework<br/>(Manifests, API Contracts, Lineage)"]
        CDM["Common Data Model (CDM)<br/>(Standardized Entities & Schemas)"]
        MIF <-->|Governs & Describes| CDM
    end

    subgraph Consumers ["Downstream Consumers"]
        LAKE["Cloud Data Lake (Parquet / CSV)"]
        BI["BI & Analytics (Power BI / Tableau)"]
        CDP["Customer Data Platform"]
    end

    CRM -->|Schema Mapping| Core
    ERP -->|Schema Mapping| Core
    API -->|Schema Mapping| Core

    Core -->|Metadata-Driven Pipelines| LAKE
    Core -->|Unified OData / REST| BI
    Core -->|Validated Profiles| CDP
```

---

## 1. Common Data Model (CDM) — The Shared Language

Also referred to as a **Canonical Data Model**, a CDM acts as a universal translator between disconnected systems (such as CRMs, ERPs, data lakes, and analytics tools). Instead of building dozens of custom integrations between every pair of apps, each system maps its data once to the central CDM.

* **Standardized Entities:** Predefined core business concepts (e.g., *Customer*, *Account*, *Product*, *Invoice*, *Incident*) that ensure every system refers to the same concept consistently.
* **Uniform Attributes & Data Types:** Strict rules for field names and formats (e.g., ensuring dates always use ISO 8601 or phone numbers follow a consistent structure).
* **Defined Relationships:** Clear mappings of how entities connect (e.g., how a *Contact* links to an *Account* or an *Order*).
* **Extensibility:** Ability to inherit standard schemas and add custom fields or industry-specific extensions without breaking compatibility.

---

## 2. Metadata Interface Framework — The Rulebook & Automation Engine

If the CDM is the blueprint, the Metadata Interface Framework is the active control layer that makes the blueprint usable across software interfaces. It exposes structural, semantic, and operational metadata through standardized files (like JSON manifests) or APIs.

* **Self-Describing Schemas (Manifests):** Uses standardized metadata files (such as `*.manifest.cdm.json` or `model.json`) to describe where physical data files live, their formatting (CSV, Parquet), column headers, and semantic meaning.
* **Interface & API Abstraction:** Exposes data objects through standard interfaces (such as OData or REST APIs) so consuming applications can query data uniformly regardless of the underlying database.
* **Metadata-Driven Orchestration:** Allows ETL/ELT pipelines to dynamically ingest, validate, and transform incoming data by reading metadata rules rather than relying on hardcoded scripts.
* **Governance & Lineage:** Tracks where data originated, how it changed across layers (e.g., Landing Zone to Raw Data Vault), and enforces role-based access permissions.

---

## Comparison Matrix

| Dimension | Common Data Model (CDM) | Metadata Interface Framework |
| :--- | :--- | :--- |
| **Primary Role** | Defines the **structure and meaning** of business data. | Defines the **exchange, discovery, and execution rules**. |
| **Core Artifacts** | Entities, attributes, data types, and relationships. | Manifest files (`.cdm.json`), API contracts, data catalogs, and lineage logs. |
| **Problem Solved** | Eliminates schema mismatches and "data silos" across apps. | Eliminates manual pipeline coding and blind data ingestion. |

---

## Sample JSON Manifest Snippets

In a CDM-compliant data lake or integration hub, metadata is separated into **Entity Definitions** (schema) and **Manifests** (physical file partitions and relationships).

### Entity Schema Definition (`Customer.cdm.json`)

Defines the logical structure, data types, and semantic traits of a `Customer` entity:

```json
{
  "jsonSchemaSemanticVersion": "1.0.0",
  "imports": [
    {
      "corpusPath": "cdm:/foundations.cdm.json"
    }
  ],
  "definitions": [
    {
      "entityName": "Customer",
      "extendsEntity": "CdmEntity",
      "displayName": "Customer Profile",
      "description": "Standardized enterprise customer record across CRM and ERP systems.",
      "hasAttributes": [
        {
          "name": "customerId",
          "dataType": "entityId",
          "isPrimaryKey": true,
          "purpose": "identifiedBy",
          "description": "Unique global identifier for the customer."
        },
        {
          "name": "fullName",
          "dataType": "name",
          "purpose": "namedBy",
          "isNullable": false
        },
        {
          "name": "emailAddress",
          "dataType": "email",
          "appliedTraits": [
            "is.sensitive.PII"
          ]
        },
        {
          "name": "createdOn",
          "dataType": "dateTime",
          "appliedTraits": [
            {
              "traitReference": "is.formatted.dateTime",
              "arguments": ["YYYY-MM-DDTHH:mm:ssZ"]
            }
          ]
        }
      ]
    }
  ]
}
```

### Manifest File (`default.manifest.cdm.json`)

Acts as the Metadata Interface entry point, linking logical entity schemas to physical storage partitions and defining entity relationships:

```json
{
  "jsonSchemaSemanticVersion": "1.0.0",
  "manifestName": "EnterpriseSalesManifest",
  "explanation": "Metadata interface manifest linking CDM schemas to Parquet storage partitions.",
  "entities": [
    {
      "type": "LocalEntity",
      "entityName": "Customer",
      "entityPath": "Customer.cdm.json/Customer",
      "dataPartitions": [
        {
          "name": "CustomerData2026Q4",
          "location": "data/Customer/2026/Q4/customers.parquet",
          "exhibitsTraits": [
            {
              "traitReference": "is.partition.format.parquet"
            }
          ]
        }
      ]
    }
  ],
  "relationships": [
    {
      "fromEntity": "Order.cdm.json/Order",
      "fromEntityAttribute": "customerId",
      "toEntity": "Customer.cdm.json/Customer",
      "toEntityAttribute": "customerId"
    }
  ]
}
```

---

## Real-World Enterprise Examples

* **Cloud Data Lakes & Analytics:** In ecosystems like [Microsoft Common Data Model](https://learn.microsoft.com/en-us/common-data-model/), tools like Power BI, Dynamics 365, and Azure Data Lake read `.cdm.json` manifests to automatically understand folder structures and entity relationships without manual schema mapping.
* **Unified API Integration:** Platforms that aggregate multiple SaaS tools (e.g., syncing Salesforce, HubSpot, and Pipedrive) use a CDM to normalize contact records into a single JSON structure, while the metadata interface handles pagination, field mapping, and query translation behind the scenes.
* **Enterprise Data Platforms:** Customer Data Platforms (CDPs) use a CDM to standardize customer profiles across raw landing zones and data vaults, while a metadata framework automates ingestion pipelines, audit trails, and compliance checks.
