# Entity Relationship Diagrams

These Mermaid files document the current conceptual domain model.

## Diagram files

| File | Responsibility |
|---|---|
| `resource-domain-erd.mmd` | Catalog, resource subtypes, copies, digital assets, contributors, categories, and access policies |
| `physical-library-erd.mmd` | Borrowers, borrowing policies, loans, reservations, fines, payments, and audit logs |
| `combined-domain-erd.mmd` | Complete model joining the resource and physical-library domains |

The physical-library diagram repeats the minimal `BOOKS` and `PHYSICAL_COPIES` entities because circulation depends on them. Their full definitions remain owned by the resource domain.

## Cardinality notation

| Mermaid notation | Meaning |
|---|---|
| `||` | Exactly one |
| `o|` | Zero or one |
| `|{` | One or many |
| `o{` | Zero or many |

Read each relationship from both ends. For example:

`USERS ||--o{ LOANS`

means each loan belongs to exactly one user, while a user may have zero or many loan records.

## Confirmed domain rules

### Resource catalog

- Each resource belongs to exactly one department in V1 through `RESOURCES.department_id`. A `RESOURCE_DEPARTMENTS` junction table is intentionally deferred until multi-department association is required.
- A resource specializes as a book, thesis, or research paper; each resource has exactly one matching subtype record based on `resource_type`.
- Physical copies belong only to books whose `book_format` is `PHYSICAL`. Each copy has its own inventory identity (for example, a barcode or accession number), and circulation references the individual copy rather than the book record.
- A resource can have zero or many digital assets.
- A digital asset can reference zero or one file blob; a file blob may back multiple digital assets.
- The database stores file metadata and storage references, not binary content. Internally stored assets are backed by a file blob; externally hosted assets provide an external URL.
- File access must be authorized through the associated resource and its access rules, not merely through knowledge of a storage key. A shared file blob must not be deleted while still referenced by digital assets.
- Resource contributors are connected through `RESOURCE_CONTRIBUTORS`, which records contribution role and ordering. Example roles include `AUTHOR`, `EDITOR`, `SUPERVISOR`, and `CO_SUPERVISOR`; the final controlled vocabulary is still to be defined.
- Thesis supervisors are represented through `RESOURCE_CONTRIBUTORS`, not as a separate text field in `THESES`.
- Every resource must have at least one category assignment.
- Categories support a parent-child hierarchy and must not contain cycles or self-parent references.
- Each resource may have zero or many access-policy records. For V1, `RESOURCE_ACCESS_POLICIES` does not contain `department_id`, because department ownership is represented by `RESOURCES.department_id` and access authorization is a separate concept. The interpretation of multiple policies (for example, OR versus AND) remains to be specified.

### Accounts and borrowing

- `user_type` is `STUDENT`, `TEACHER`, or `STAFF`.
- `authorization_role` is a separate concept. V1 supports one authorization role per user.
- Library staff have the `ADMIN` authorization role.
- STAFF accounts are strictly administrative and cannot borrow.
- Borrowing policies are defined for STUDENT and TEACHER.
- A physical copy may have at most one active loan at a time.
- A user cannot borrow while they have an outstanding unpaid fine.
- Loan duration and maximum renewal count are snapshotted on the loan.
- A user cannot reserve a book while they have an active loan for that same book.

### Reservations

- Reservations target a book catalog record, not a specific copy at the time of request.
- The queue is FIFO.
- A physical copy may be allocated when a reservation becomes ready.
- The pickup period is two days from `ready_at`.
- An uncollected reservation expires and its copy can be offered to the next eligible reservation.
- A reservation may produce zero or one loan; a loan may originate from zero or one reservation.

### Fines and payments

- A fine belongs to one responsible user.
- A fine may reference zero or one loan. This supports standalone charges and preserves fines after loan deletion.
- A loan may generate zero or many fines.
- A fine can have zero or many payment records.
- Partial payments are supported.
- Financial records are never automatically deleted.
- `FINES.loan_id` should use `ON DELETE SET NULL` when the loan-retention process deletes an eligible loan.
- Fine corrections should use explicit statuses or adjustment records rather than hard deletion. Refund/reversal modeling remains a later design decision.

### Retention and audit logs

- Completed loans are eligible for deletion six months after `returned_at`.
- Loans with `returned_at = NULL` are never deleted by the retention worker.
- Fines and payments have retention rules independent of loans; financial records are never deleted.
- Audit logs have a separate periodic cleanup schedule, such as once per academic year.
- Export audit logs to an archive (CSV recommended for inspection, with a JSON manifest) and verify the archive before deleting the corresponding database records.
- `AUDIT_LOGS.entity_id` is intentionally a polymorphic reference, not a foreign key, so a log can remain after its target record is deleted.

## Notes about ERD limitations

The ERD shows structural relationships. Some important rules need application logic, database constraints, or background jobs later:

- Exactly one subtype row must exist for each `RESOURCES.resource_type`.
- Only physical-format books can have physical copies.
- Every resource must have at least one category.
- A copy can have only one active loan.
- FIFO reservation allocation and the two-day pickup expiry.
- Blocking borrowing when an outstanding fine exists.
- Preventing reservation when the user already has that book on loan.
- Loan and audit-log retention workflows.
- Authorization checks and password verification.

Do not treat the Mermaid diagram alone as enforcing these rules.
