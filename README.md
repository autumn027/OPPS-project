# Smart Attendance (Rollcall)

Java 21 web-based attendance management system with role-based dashboards (`Admin`, `Professor`, `Student`), rotating QR code check-ins, 75% attendance analytics, CSV import/export, persistent file audit logging, and PostgreSQL persistence.

## Object-Oriented Architecture

| Concept | Implementation |
| :--- | :--- |
| **Encapsulation** | `User` (`private final` fields with getters), `FileAuditLogger`, `AttendanceException` |
| **Abstraction** | `abstract class User`, interfaces `AuditLogger`, `Exportable`, and `Db.Work<T>` |
| **Inheritance** | `AdminUser`, `ProfessorUser`, and `StudentUser` extend `User` |
| **Polymorphism** | Dynamic dispatch via `u.renderDashboard(c, s)` and role permission overrides (`canManageSystem()`, `canTakeRoll()`, `canSelfCheckIn()`) |
| **Interfaces** | `AuditLogger` (`FileAuditLogger`), `Exportable` (`AttendanceCsvExporter`), `Db.Work<T>` |
| **Exception Handling** | Custom `AttendanceException`, JDBC transaction rollback in `Db.transaction()`, `try-with-resources` |
| **File Handling** | `FileAuditLogger` persists events to `audit.log` via `java.nio.file.Files`, plus CSV bulk import/export |
| **Database Connectivity** | JDBC + PostgreSQL (`PreparedStatement`, transactions, foreign keys, `CHECK` constraints) |

## Running on Replit

1. Create a new **Java** Repl (or import this project via GitHub).
2. Upload `smart-attendance-replit.zip` and extract it in the Shell: `unzip -o smart-attendance-replit.zip`.
3. Add a **PostgreSQL** database from Replit Tools (auto-detected via `PGHOST`/`PGDATABASE`/`PGUSER`/`PGPASSWORD`), **or** set `DB_URL`, `DB_USER`, and `DB_PASSWORD` in **Secrets**.
4. Add `ADMIN_PASSWORD` (at least 12 characters) in **Secrets**.
5. Click **Run** and log in as username `admin` with your `ADMIN_PASSWORD`.
