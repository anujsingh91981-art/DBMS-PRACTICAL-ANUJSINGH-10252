# DBMS Practical Assignment

- **Name:** Anuj Singh
- **Roll Number / ERP:** RU-25-10332
- **Database platform:** PostgreSQL (version: fill in after running `psql --version`)

## Practicals attempted
| Unit | Questions | Titles |
|---|---|---|
| 1 | 1.1, 1.2 | University Database Blueprint; Clinic Database |
| 2 | 2.1, 2.2 | Campus Placement ER Model; Keys and Integrity Constraints |
| 3 | 3.1, 3.2 | Academic Records; Retail Analytics |
| 4 | 4.1, 4.2 | Candidate-Key Analyzer; Normalization to BCNF |
| 5 | 5.1, 5.2 | Payroll Procedures; Audit Triggers |

## How to run
1. Install PostgreSQL 12 or later and make sure `psql` and `createdb` are on the PATH.
2. Linux/macOS: `bash run_all.sh`. Windows: `powershell -ExecutionPolicy Bypass -File run_all.ps1`
3. If asked for a password repeatedly, set the `PGPASSWORD` environment variable first.
4. Outputs are saved in each `Unit_X/outputs/` folder.

To run one script: `psql -U postgres -d dbms_practical -a -f Unit_1/Unit_1_Q1_1.sql`

Some statements raise `ERROR` on purpose to show that constraints and permissions work.

**Note:** each script first drops and recreates its own schema (q11, q12, ...). Script 5.2 also creates three roles starting with `q52_`, so run it as a superuser.
