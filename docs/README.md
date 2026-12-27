# Documentation

This folder contains design documentation for the University Library Management System.

## ERD documentation

See [`erd/README.md`](erd/README.md) for the diagrams and domain rules.

## Design-first workflow

The diagrams are conceptual ERDs. They describe entities, relationships, and cardinalities; they are not PostgreSQL table definitions. Database-specific types, indexes, check constraints, delete actions, and migrations will be designed after the domain model is approved.

## Documentation maintenance

This documentation is a living project record and should be updated as the project evolves. When a design decision changes:

1. Update the relevant domain explanation.
2. Update the confirmed rules and ERD cardinality documentation if affected.
3. Update the Mermaid ERD source.
4. Regenerate exported diagram images if the repository includes them.
5. Update the roadmap and record important design decisions.

Avoid documenting a proposed feature as implemented. Clearly distinguish confirmed decisions, planned work, and unresolved questions.
