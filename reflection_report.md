# Reflection Report

## Challenges Faced During the Schema Refactor

The most significant challenge was choosing the right shard key for the `orders` collection. A naive choice — such as sharding on `_id` or `created_at` alone — would create hot spots, where all recent writes land on a single shard while older shards sit idle. Selecting a compound key `(user_id, created_at)` distributes writes by user while preserving time-range locality, but it required reasoning carefully about how both OLTP queries and analytical rollups would traverse the cluster. A second challenge was reconciling consistency and analytics freshness: the pre-aggregated collections are updated asynchronously via change streams, meaning there is a brief window where a completed order is not yet reflected in the `daily_sales` or `product_sales_summary` documents. Accepting this eventual consistency for analytics while preserving strong consistency for transactional data required drawing a clear boundary between the two subsystems.

## How the New Requirements Affected Design Decisions

The analytics requirement pushed the design toward denormalization. Rather than querying raw order documents at runtime — which would require full collection scans across multiple shards — pre-aggregated summary documents were introduced. This shifted write complexity upward (each order write now also triggers summary updates) in exchange for dramatically faster read performance for dashboards and trend queries. The high-availability requirement drove the adoption of multi-shard replica sets with `w: "majority"` write concern on critical paths, ensuring that a primary node failure causes only a brief election delay rather than data loss or downtime.

## How the Refactor Improved the System

The refactored design achieves horizontal scalability through sharding, meaning throughput and storage capacity can grow by adding shards without application changes. Availability improved because each shard is an independent replica set — a failure in one shard does not affect the others, and automatic failover keeps the system operational. Query performance for analytics improved by orders of magnitude: a "top products this month" query that previously required aggregating millions of order documents now reads from a small `product_sales_summary` collection, reducing latency from seconds to milliseconds.
