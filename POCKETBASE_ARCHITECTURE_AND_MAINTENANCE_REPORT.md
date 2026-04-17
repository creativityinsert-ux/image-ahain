# PocketBase Backend Configuration Report

## Summary
This project utilizes a customized PocketBase architecture designed for high-frequency message archiving with a strict circular buffer (batch pool) strategy. All maintenance, storage reclamation, and rotation logic are handled at the SQLite database layer to ensure performance and prevent disk bloat.

## SQLite Optimization & Maintenance
The following configurations have been applied to both `data.db` and `auxiliary.db`:

* **`PRAGMA journal_mode = DELETE;`**: Replaced standard WAL mode to eliminate temporary file growth.
* **`PRAGMA auto_vacuum = FULL;`**: Configured to physically reclaim disk space immediately after records are deleted.
* **`VACUUM;`**: Executed to perform full database defragmentation and file-size optimization.

## Circular Buffer Implementation (Batch Pool)
To manage a rolling pool of 1,000,000 messages, the following SQLite trigger was installed on the `message_history` collection:

```sql
CREATE TRIGGER IF NOT EXISTS enforce_batch_pool
AFTER INSERT ON message_history
BEGIN
    DELETE FROM message_history
    WHERE id NOT IN (
        SELECT id FROM message_history
        ORDER BY created DESC
        LIMIT 1000000
    );
END;
```

* **Logic:** Every time a new message is inserted, this trigger ensures the table count never exceeds 1,000,000.
* **Performance:** Deletion is indexed by the `created` timestamp, allowing the operation to execute in milliseconds.

## Log Management
* **Request Logging:** Disabled globally (`log retention = 0`) to prevent system bloat.
* **Cleanup:** Existing request logs in `auxiliary.db` have been purged to maintain minimal storage footprint.

## Database Schema
The database structure is defined in `pb_schema.json` (included in this repository). Please refer to this file for field types and validation rules.
