---
slug: managing-data-skew-partition-by-time-not-entity
title: "Managing Data Skew: Partition by Time, Not Entity"
description: Manage data skew in a 300M row table effectively. Learn why range partitioning by timestamp beats entity partitioning for performance, TTL, and maintenance.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-07-29T23:24:47.392Z
updatedTime: 2026-07-29T23:24:47.392Z
chatId: 60a3442a-5355-4df6-b4d1-7b220035c9fb
redirects: []
---
Data skew is one of the most common challenges in database management. Imagine a table with 300 million rows where the top 5 entities account for a whopping 50% of the total data. This scenario—high volume combined with heavy imbalance—often leads administrators to ask: should we partition by the entity, the timestamp, or both?

For this specific use case, the industry-standard recommendation is **Range Partitioning by Timestamp**, supplemented by smart indexing strategies. Here is why this approach is superior and how to handle the operational nuances that come with it.

### Why Timestamp Partitioning Wins
When you have a "long tail" of data (where the remaining 50% of data is spread across thousands of smaller entities), partitioning by Entity creates more problems than it solves.

If you partition by Entity (List Partitioning), your Top 5 entities get their own dedicated partitions, which is great. However, the thousands of smaller "long tail" entities all get lumped into a massive "Default" partition. You haven't actually optimized the storage for 50% of your data; you've just isolated the VIPs, leaving the rest of the table unwieldy.

**Timestamp Partitioning (Range)** solves this by distributing data evenly. If you partition by month, every month holds roughly the same amount of data, regardless of which entity generated it. This allows for:
*   **Even Distribution:** No single partition becomes a unmanageable giant.
*   **Efficient TTL:** You can instantly delete old data (e.g., `DROP TABLE data_2020_01`) rather than running expensive `DELETE` commands that bloat the database.
*   **Common Query Patterns:** Most analytical queries look for "activity in the last X days." Time-based partitioning allows the query planner to ignore 99% of the table immediately (Partition Pruning).

### Optimizing for the "Top 5"
Since the Top 5 entities dominate the volume, you might worry that they will slow down the time-partitioned tables. You can solve this without resorting to sub-partitioning by using **Partial Indexes**.

Instead of indexing every single row for every small entity (which bloats the disk), create indexes specifically for your heavy hitters:

```sql
-- Create an index ONLY for the top 5 on the active partitions
CREATE INDEX idx_tbl_big_guys 
ON your_table (entity_id) 
WHERE entity_id IN ('id_1', 'id_2', 'id_3', 'id_4', 'id_5');
```

This keeps indexes small, fast, and relevant to the data that actually matters.

### Why Not Hybrid (Both)?
Partitioning by both Entity and Time (Sub-partitioning) is usually an anti-pattern unless you are dealing with Petabytes of data. If you have 50 entities and 12 months of data, you create 600 physical files. If you have thousands of entities, the file system overhead becomes a nightmare. Stick to simple Time partitioning and let your indexes handle the entity filtering.

### How Many Partitions Is Too Many?
For a 300M row table, you should aim for partitions containing roughly 20M to 50M rows each.

*   **Monthly:** This is usually the sweet spot. If your table holds a few years of data, you will have 30–60 partitions. This is perfectly safe for PostgreSQL.
*   **Daily:** Avoid this for long-term retention. 300M rows / 365 days creates very small partitions, potentially resulting in thousands of files. This adds significant planning overhead for the database.

**Recommendation:** Keep the total partition count under 200 for optimal performance.

### What Happens When I Delete a Partition?
One of the biggest benefits of partitioning is data lifecycle management. If you need to purge data from a specific month, you can run a `DROP` command on that specific child partition.

Because partitions are physical files on the disk, this operation is **instantaneous**. It does not scan rows or generate heavy WAL (Write-Ahead Log) traffic. It simply deletes the file from the OS.

If you want to be cautious, you can `DETACH` a partition first. This moves the partition out of the main table view but keeps the data on disk, allowing you to back it up before permanently dropping it.

### Will My Application Queries Break?
Ideally, no. Modern PostgreSQL (version 10+) uses Declarative Partitioning, which is designed to be transparent to the application.

*   **INSERTS:** You continue to insert into the `parent` table name. PostgreSQL automatically routes the row to the correct time-based partition.
*   **SELECTS:** Queries will *work* without changes, but they may not be *fast* without changes.

**The Critical Rule:**
For partitioning to improve performance, your queries **must** filter by the partition key (the timestamp).

*   **Fast:**
    ```sql
    SELECT * FROM my_table 
    WHERE created_at >= '2023-01-01' AND entity_id = 'BigClient';
    ```
    The database sees the date, realizes it only needs the "Jan 2023" partition, and ignores everything else.

*   **Slow:**
    ```sql
    SELECT * FROM my_table 
    WHERE entity_id = 'BigClient';
    ```
    The database has no idea which partition contains 'BigClient'. It is forced to scan **every single partition** to find the rows, nullifying the performance benefits of partitioning.

### Summary
For a 300M row table with data skew:
1.  **Strategy:** Partition by Timestamp (Monthly).
2.  **Optimization:** Use partial indexes for your high-volume entities.
3.  **Maintenance:** Use `DROP` or `DETACH` for old data to keep storage lean.
4.  **Code:** Ensure your developers always include time filters in their queries to leverage partition pruning.