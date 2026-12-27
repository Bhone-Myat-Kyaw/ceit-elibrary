# University Library Management System

A department-focused university e-library and physical library management system.

## Project scope

The system combines a searchable resource catalog and physical library circulation.

- Resource catalog: books, theses, research papers, contributors, categories, and access policies.
- Digital resources: digital assets and references to externally stored file blobs.
- Physical library: copies, borrowing policies, loans, reservations, fines, and payments.
- Administration: user authorization and audit logging.

The current version is scoped to one department. Each resource belongs to one department. Multi-department resource association may be considered in a later version.

## Goals

- Provide one searchable catalog for different academic resource types.
- Keep shared catalog information separate from resource-type-specific information.
- Track individual physical copies independently from their catalog records.
- Support digital files and externally hosted digital resources.
- Organize resources with reusable contributors and hierarchical categories.
- Apply resource-level access policies.
- Model physical library workflows such as borrowing, returning, reservations, fines, and payments.

## Domain design status

The conceptual domain model is being designed before selecting or implementing the database schema. The ERDs in `docs/erd/` are conceptual design artifacts, not executable SQL migrations.

See:

- [`docs/README.md`](docs/README.md) for documentation navigation.
- [`docs/erd/README.md`](docs/erd/README.md) for ERD descriptions, cardinality notation, and confirmed business rules.
- [`docs/erd/combined-domain-erd.mmd`](docs/erd/combined-domain-erd.mmd) for the complete model.

## Important current-version decisions

### Accounts and authorization

- `user_type`: `STUDENT`, `TEACHER`, or `STAFF`.
- `authorization_role`: one role per user in V1.
- Students and teachers can borrow according to their borrowing policies.
- Staff accounts are strictly administrative and cannot borrow.
- Library staff use the `ADMIN` authorization role.
- Passwords are stored as password hashes, never plaintext passwords.
- If multiple roles per person become a requirement, the model can evolve to `ROLES` and `USER_ROLES`.

### Physical borrowing

- Borrowing limits and renewal limits are configurable by borrower type.
- The loan stores snapshots of the applicable loan duration and maximum renewals.
- A physical copy can have at most one active loan at a time.
- A user with an outstanding unpaid fine cannot borrow.
- Loan status is derived from timestamps rather than stored as a separate status field.
- A user cannot reserve a book while they already have an active loan for that same book.
- Reservations use FIFO ordering.
- The pickup period is two days from the time a reservation becomes ready for pickup.

### Fines and payments

- Fines may be associated with a loan, but standalone fines are also allowed.
- A fine can have multiple partial payments.
- Financial records are never automatically deleted.
- When an old loan is deleted, its fine remains and `FINES.loan_id` is set to `NULL`.
- Fine records retain snapshots of relevant loan and copy information.

### Retention and audit logs

- Completed loans are eligible for deletion six months after `returned_at`.
- Loans with `returned_at = NULL` are never removed by the loan-retention worker.
- Fine and payment records are retained independently of loan records.
- Audit logs have a separate cleanup schedule, for example once per academic year.
- Audit logs must be exported and verified before database cleanup. CSV is recommended for inspection, with a JSON manifest for archive metadata.

## Design principles

- Model the domain before writing database DDL.
- Keep shared metadata separate from type-specific attributes.
- Use junction tables for many-to-many relationships.
- Track physical inventory at the individual-copy level.
- Keep binary files outside the relational database; store their metadata and references in the database.
- Prefer the simplest design that satisfies version 1 requirements.
- Defer speculative complexity until a real requirement justifies it.

## Development roadmap

The project is being designed in domain-focused phases.

- [x] Establish initial resource catalog concepts.
- [x] Decide on a unified `RESOURCES` catalog and subtype tables.
- [x] Model physical copies separately from book catalog records.
- [x] Model digital assets and reusable file blobs.
- [x] Replace the author-only model with general contributors.
- [x] Add hierarchical categories.
- [x] Decide on one department per resource for version 1.
- [x] Decide that resources require at least one category.
- [x] Decide that resources can have multiple digital assets and access policies.
- [x] Design the physical library operations domain.
- [x] Integrate the catalog and physical operations domains.
- [ ] Review and finalize the complete conceptual ERD and domain constraints.
- [ ] Define entity attributes, optionality, uniqueness, and domain constraints.
- [ ] Resolve remaining access-policy and financial-adjustment rules.
- [ ] Choose the implementation stack and database.
- [ ] Translate the approved conceptual model into a logical/physical database design.
- [ ] Plan API and application architecture.
- [ ] Implement, test, and document incrementally.
