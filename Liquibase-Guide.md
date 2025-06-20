# Liquibase Convention Guide

## Purpose

This guide defines standard conventions and rules for writing and maintaining Liquibase changelog files in our project. It ensures consistency, readability, traceability, and minimizes merge conflicts across the team.

---

## Basic Configuration

Liquibase is configured via Spring Boot:

```yaml
spring:
  liquibase:
    enabled: true
    change-log: classpath:db/changelog/db.changelog-master.xml
```
* Main changelog file: `db.changelog-master.xml`
* All individual changelog files are stored under:
`src/main/resources/db/changelog/changes/`

## Changelog Folder Structure

```
db/
└── changelog/
    ├── db.changelog-master.xml
    └── changes/
        ├── 1.0.0/
        │   ├── db.changelog-1.0.0-1750425870.xml
        │   ├── db.changelog-1.0.0-1750425883.xml
        │   └── ...
```
* Group files by release version.
* Each file contains logically related database changes.

## File Naming Convention

**Format**:

`db.changelog-<release version>-<timestamp>.xml`

**Examples**:

* `db.changelog-1.0.0-1750425870.xml`
* `db.changelog-1.0.0-1750425883.xml`

**Naming Rules**:

* Use lowercase and hyphens
* Keep names clear and descriptive
* Follow chronological order

## ID & Author Convention

Each `<changeSet>` must contain:

* A unique id across the entire codebase

* Github ID of author

**ID format:**
`<timestamp>_<order>`

**Example:**

```
<changeSet id="20240620100000_01" author="viethoangat01">
  ...
</changeSet>
<changeSet id="20240620100000_02" author="viethoangat01">
  ...
</changeSet>
```

