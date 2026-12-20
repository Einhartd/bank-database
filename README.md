# Bank Database System

Relational banking database system built in **PostgreSQL** and migrated to **MS SQL Server**, covering schema design, role-based access control, query & index performance benchmarking, automated exchange-rate update jobs, and backup/recovery workflows.

## Repository Structure

```text
General/Scripts/
├── Part_1/
│   ├── setup/          # Schemas, security/party/domain tables, relations, and constraints
│   ├── inserts/        # Dictionary and synthetic domain seed data
│   ├── roles/          # RBAC roles and permissions (admin, employee, client)
│   ├── views/          # Role-scoped views for clients and employees
│   ├── queries/        # Analytical queries (top active clients, high-risk loan detection)
│   ├── index/          # Simple vs. composite index benchmarks
│   ├── python/         # Python data generation / helper scripts
│   └── Setup_full.sql  # Consolidated setup script
└── Part_2/
    ├── Backup/         # PostgreSQL dump and global roles backup
    ├── Job/            # Scheduled currency exchange-rate update jobs (PostgreSQL & MS SQL)
    └── Migration/      # PostgreSQL → MS SQL Server migration scripts (manual & hybrid)
```

## Key Features

- **Normalized Banking Schema** — Separated schemas for security, parties, shared dictionaries, and core banking entities with full referential integrity and constraints.
- **Role-Based Access Control (RBAC)** — Dedicated `admin`, `employee`, and `client` roles paired with restricted views.
- **Performance Optimization** — Comparative benchmarks of simple and composite indexes on analytical workloads.
- **Operations & Migration** — Automated exchange-rate update jobs (Python + shell/cron) and cross-engine migration from PostgreSQL to MS SQL Server.
