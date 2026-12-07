# Database

## How do you handle database schema changes with zero downtime?

1. `Expand`: Make the addition (+) changes only and no update (~) or delete (-) changes.
   - such as adding new nullable columns or creating new tables without modifying or deleting existing columns.
2. `Deploy`: Deploy application code that supports both the old and new schema. This ensures that old and new application versions can run simultaneously.
3. `Migrate`: I migrate existing data using background jobs and batch processing to avoid locking large tables or impacting production performance.
4. `Switch`: Once the data migration is complete, I gradually switch application reads and writes to the new schema. I also monitor application errors, database performance, and data consistency.
5. `Contract`: Finally, after confirming that no application code depends on the old schema, I remove/update deprecated columns or tables in a separate deployment.
