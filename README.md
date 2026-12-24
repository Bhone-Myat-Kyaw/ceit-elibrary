# Department Library Management System

> **Project status:** Domain design and conceptual ERD\
> **Documentation status:** Living document --- update as requirements
> and design decisions evolve.

## 1. Project Overview

The Department Library Management System is intended to support the
discovery and management of academic resources, alongside the
operational workflows of a physical department library.

The catalog is designed to support different kinds of academic
resources, including:

-   Books (physical and electronic editions)
-   Theses
-   Research papers
-   Additional academic resource types that may be introduced later

The project is being designed incrementally. The current work focuses on
establishing a sound domain model and conceptual entity relationships
before implementing the database schema.

## 2. Project Goals

-   Provide one searchable catalog for different academic resource
    types.
-   Keep shared catalog information separate from resource-type-specific
    information.
-   Track individual physical copies independently from their catalog
    records.
-   Support digital files and externally hosted digital resources.
-   Organize resources with reusable contributors and hierarchical
    categories.
-   Apply resource-level access policies.
-   Support physical library workflows such as borrowing, returning, and
    reservations in a later design phase.

## 3. Current Scope

### In scope for the current design

-   Unified resource catalog
-   Book, thesis, and research-paper subtypes
-   Physical book copies
-   Digital assets and file metadata
-   Contributors and contribution roles
-   Hierarchical categories
-   Department association
-   Resource access policies

### Planned for subsequent design

The physical library operations domain has not yet been modeled. It is
expected to cover:

-   Library users and their eligibility
-   Loans and loan history
-   Borrowing and returns
-   Reservations / holds
-   Overdue handling and fines, if required
-   Borrowing limits and other library rules

### Not finalized

The implementation technology stack, deployment architecture,
authentication approach, and detailed file-delivery implementation have
not been finalized in this documentation baseline. These should be
recorded once decisions are made.

## 4. Resource Domain Design

### 4.1 Unified resource model

`RESOURCES` is the common catalog entity. It stores information shared
by discoverable resources, such as title, description, resource type,
publication date, and department association.

Type-specific information belongs in subtype tables:

  Entity              Responsibility
  ------------------- -----------------------------------
  `RESOURCES`         Shared catalog metadata
  `BOOKS`             Book-specific metadata and format
  `THESES`            Thesis-specific metadata
  `RESEARCH_PAPERS`   Research-paper-specific metadata

A resource is expected to have exactly one matching subtype record based
on its `resource_type`. This is a domain invariant; the conceptual ERD
alone does not enforce it.

### 4.2 Books and physical copies

A physical book catalog record can have zero or many physical copies.
Each physical copy belongs to exactly one book record.

Each physical copy has its own inventory identity, such as a barcode or
accession number. Borrowing operations should reference the individual
`PHYSICAL_COPIES` record rather than the general book catalog record.

Physical copies should only be associated with book records whose
`book_format` is `PHYSICAL`.

### 4.3 Digital assets and file blobs

A resource can have zero or many digital assets. Each digital asset
belongs to exactly one resource.

A digital asset may reference zero or one `FILE_BLOBS` record:

-   Internally stored content is backed by a file blob.
-   Externally hosted content can be represented by an external URL.
-   A file blob may be reused by multiple digital assets.

The database stores file metadata and storage references, not the binary
file itself. The actual storage technology and upload flow remain
implementation decisions.

File access must be authorized through the associated resource and its
access rules, not merely through knowledge of a storage key.

### 4.4 Contributors

`CONTRIBUTORS` represents people associated with resources.
`RESOURCE_CONTRIBUTORS` is the junction table between resources and
contributors.

The junction table records the contribution role and ordering. Example
roles include:

-   `AUTHOR`
-   `EDITOR`
-   `SUPERVISOR`
-   `CO_SUPERVISOR`

These are illustrative role values; the final controlled vocabulary is
still to be defined.

Thesis supervisors are represented through `RESOURCE_CONTRIBUTORS`, not
as a separate text field in `THESES`.

### 4.5 Categories

Resources and categories have a many-to-many relationship through
`RESOURCE_CATEGORIES`.

Every resource must be assigned at least one category. A category may be
assigned to zero or many resources.

Categories are hierarchical. `CATEGORIES.parent_category_id` references
another category:

-   A parent category may have zero or many child categories.
-   A category may have zero or one parent.
-   The hierarchy must not contain cycles.
-   A category cannot be its own parent.

Example:

``` text
Computer Science
├── Artificial Intelligence
│   ├── Machine Learning
│   └── Deep Learning
├── Software Engineering
└── Database Systems
```

### 4.6 Department association

For version 1, each resource belongs to exactly one department. A
department can manage zero or many resources.

The design uses `RESOURCES.department_id` directly. A many-to-many
`RESOURCE_DEPARTMENTS` junction table is intentionally deferred until
multi-department association is actually required.

### 4.7 Resource access policies

A resource may have zero or many access-policy records. Each policy
belongs to exactly one resource.

For version 1, `RESOURCE_ACCESS_POLICIES` does not contain
`department_id`, because department ownership is already represented by
`RESOURCES.department_id`. Ownership/management and access authorization
are separate concepts.

The meaning and combination of multiple policies (for example, whether
rules are combined with AND or OR) still need to be defined before
implementation.

## 5. Current Conceptual ERD

The ERD below reflects the current resource-domain decisions. It is a
conceptual model, not a PostgreSQL schema.

![Current resource-domain ERD](docs/erd/resource-domain-erd.png)

Editable Mermaid source:
[`docs/erd/resource-domain-erd.mmd`](docs/erd/resource-domain-erd.mmd).

The Mermaid source can be rendered in GitHub-compatible Mermaid viewers
or edited with a Mermaid-compatible diagram editor.

## 6. Relationship and Cardinality Summary

  -------------------------------------------------------------------------
  Relationship            Type                    Cardinality
  ----------------------- ----------------------- -------------------------
  Department → Resources  One-to-many             Department: 0..N
                                                  resources; Resource:
                                                  exactly 1 department

  Resource → Book         One-to-one optional     Resource: 0..1 book;
                          subtype                 Book: exactly 1 resource

  Resource → Thesis       One-to-one optional     Resource: 0..1 thesis;
                          subtype                 Thesis: exactly 1
                                                  resource

  Resource → Research     One-to-one optional     Resource: 0..1 paper;
  paper                   subtype                 Paper: exactly 1 resource

  Book → Physical copies  One-to-many             Book: 0..N copies; Copy:
                                                  exactly 1 book

  Resource → Digital      One-to-many             Resource: 0..N assets;
  assets                                          Asset: exactly 1 resource

  File blob → Digital     One-to-many, optional   Blob: 0..N assets; Asset:
  assets                  on asset side           0..1 blob

  Resource ↔ Contributor  Many-to-many            Implemented through
                                                  `RESOURCE_CONTRIBUTORS`

  Resource ↔ Category     Many-to-many            Resource: 1..N
                                                  categories; Category:
                                                  0..N resources

  Category → Child        Self-referencing        Parent: 0..N children;
  categories              one-to-many             Child: 0..1 parent

  Resource → Access       One-to-many             Resource: 0..N policies;
  policies                                        Policy: exactly 1
                                                  resource
  -------------------------------------------------------------------------

### Mermaid cardinality notation

  Symbol   Meaning
  -------- --------------
  `||`     Exactly one
  `o|`     Zero or one
  `|{`     One or many
  `o{`     Zero or many

For a many-to-many relationship, the ERD uses two one-to-many
relationships connected through a junction table.

## 7. Current Entity Inventory

  -----------------------------------------------------------------------
  Entity                              Purpose
  ----------------------------------- -----------------------------------
  `DEPARTMENTS`                       Department reference data

  `RESOURCES`                         Shared resource catalog

  `BOOKS`                             Book subtype

  `THESES`                            Thesis subtype

  `RESEARCH_PAPERS`                   Research-paper subtype

  `PHYSICAL_COPIES`                   Individual physical inventory items

  `DIGITAL_ASSETS`                    Digital content associated with
                                      resources

  `FILE_BLOBS`                        Metadata for internally stored
                                      binary files

  `CONTRIBUTORS`                      People who contribute to resources

  `RESOURCE_CONTRIBUTORS`             Resource--contributor junction and
                                      contribution details

  `CATEGORIES`                        Hierarchical resource categories

  `RESOURCE_CATEGORIES`               Resource--category junction

  `RESOURCE_ACCESS_POLICIES`          Resource-level access rules
  -----------------------------------------------------------------------

## 8. Important Domain Invariants

The following rules must be considered during database and application
implementation:

1.  Every resource must have exactly one matching subtype record.
2.  Only physical-format books may have physical copies.
3.  Every resource must have at least one category.
4.  A resource--category pair must not be duplicated.
5.  A resource--contributor assignment must not be duplicated
    unintentionally.
6.  Category parent relationships must not contain cycles.
7.  Internal digital assets must reference stored file metadata;
    external assets must provide an external location.
8.  A resource's access authorization must not be bypassed by direct
    access to a file storage key.
9.  A shared file blob must not be deleted while it is still referenced
    by digital assets.

Some invariants cannot be guaranteed by ordinary foreign keys alone.
Their eventual enforcement mechanism must be selected during
implementation.

## 9. Development Roadmap

The project is being designed in domain-focused phases.

-   [x] Establish initial resource catalog concepts.
-   [x] Decide on a unified `RESOURCES` catalog and subtype tables.
-   [x] Model physical copies separately from book catalog records.
-   [x] Model digital assets and reusable file blobs.
-   [x] Replace the author-only model with general contributors.
-   [x] Add hierarchical categories.
-   [x] Decide on one department per resource for version 1.
-   [x] Decide that resources require at least one category.
-   [x] Decide that resources can have multiple digital assets and
    access policies.
-   [ ] Finalize any remaining resource-domain implementation rules.
-   [ ] Design the physical library operations domain.
-   [ ] Integrate catalog and physical operations domains.
-   [ ] Review the complete ERD and domain constraints.
-   [ ] Design the PostgreSQL schema.
-   [ ] Plan API and application architecture.
-   [ ] Implement, test, and document incrementally.

## 10. Documentation Maintenance

This README is a living project document and should be updated as the
project evolves.

When a design decision changes:

1.  Update the relevant domain explanation.
2.  Update the entity inventory and cardinality summary if affected.
3.  Update the Mermaid ERD source.
4.  Regenerate the ERD image.
5.  Update the roadmap and record important design decisions.

Avoid documenting a proposed feature as implemented. Clearly distinguish
confirmed decisions, planned work, and unresolved questions.

## 11. Design Principles

-   Model the domain before writing database DDL.
-   Keep shared metadata separate from type-specific attributes.
-   Use junction tables for many-to-many relationships.
-   Track physical inventory at the individual-copy level.
-   Keep binary files outside the relational database; store their
    metadata and references in the database.
-   Prefer the simplest design that satisfies version 1 requirements.
-   Defer speculative complexity until a real requirement justifies it.
