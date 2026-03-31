---
title: "Why Full Table Scans Are Misunderstood"
date: 2026-03-30
draft: false
categories: ["databases"]
---

Everyone learns that full table scans are bad. Slap an index on it, job done. But that rule breaks down more often than people admit.

## When an index makes things worse

Indexes aren't free. Each one adds overhead to writes, takes up disk space, and — crucially — can actually be *slower to read* than a sequential scan when you're touching a large fraction of the table.

The database has to make a choice: follow index pointers jumping around the heap, or just read pages top to bottom. For small, selective queries, the index wins. For anything touching more than ~5–10% of rows, the sequential scan often wins.

```sql
EXPLAIN ANALYZE
SELECT * FROM events WHERE created_at > now() - interval '1 year';
```

If you see `Seq Scan` here, the planner isn't broken — it might just be right.

## The actual lesson

The problem was never full table scans. The problem is *unexpected* full table scans on tables you assumed were small.

Know your data sizes. Check your query plans. Don't add indexes reflexively.
