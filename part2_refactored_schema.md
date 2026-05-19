# Part 2: Refactored Schema — Analytics, High Availability & Partition Tolerance

## New Requirements Summary

| Requirement | Strategy Applied |
|-------------|-----------------|
| Large-scale analytical queries on sales/trends | Denormalization + pre-aggregated collections |
| High availability & partition tolerance | Replication (replica sets) + sharding |
| Sustained high write throughput | Sharding with carefully chosen shard keys |

---

## Architectural Changes Overview

```
               ┌─────────────────────────────────┐
               │        Application Layer         │
               └────────────┬────────────────────┘
                            │
          ┌─────────────────┼──────────────────┐
          ▼                 ▼                  ▼
   ┌─────────────┐  ┌─────────────┐   ┌──────────────┐
   │  Shard 1    │  │  Shard 2    │   │   Shard N    │
   │ (users,     │  │ (orders,    │   │  (analytics) │
   │  products)  │  │  sessions)  │   │              │
   └──────┬──────┘  └──────┬──────┘   └──────┬───────┘
          │                │                 │
   3-node replica    3-node replica    3-node replica
   set (P+2S)        set (P+2S)        set (P+2S)
```

**Config servers** (3-node replica set) maintain cluster metadata.  
**mongos** routers distribute queries to correct shards.

---

## 1. Sharding Strategy

### `orders` collection — shard on `(user_id, created_at)`

```js
sh.shardCollection("ecommerce.orders", { user_id: 1, created_at: 1 })
```

- Hashed on `user_id` first → distributes write load across shards.
- Range on `created_at` → time-range queries stay on the same shard.
- Avoids hot spots caused by sequential `_id` or timestamp-only keys.

### `products` collection — shard on `category` (hashed)

```js
sh.shardCollection("ecommerce.products", { category: "hashed" })
```

- Catalog reads distribute across shards by category.
- Full-text index is kept per shard; `mongos` merges results.

---

## 2. Replication for High Availability

Each shard runs as a **3-node replica set**:

```
Primary  ──writes──> Secondary-1 (sync)
         ──writes──> Secondary-2 (sync, can be geo-distributed)
```

| Setting | Value | Reason |
|---------|-------|--------|
| `w: "majority"` | Orders, Payments | Durability — survives primary failover |
| `w: 1` | Sessions, Analytics writes | Speed — data can be reconstructed |
| `readPreference: secondaryPreferred` | Product catalog, Analytics reads | Offload reads from primaries |
| `readConcern: "majority"` | Order status, Payment status | No stale reads on critical data |

**Automatic failover:** If a primary goes down, election promotes a secondary within ~10 seconds — satisfying the High Availability requirement without manual intervention.

---

## 3. Pre-Aggregated Analytics Collections (Denormalization)

Instead of running aggregation pipelines over the full `orders` collection (expensive at scale), a **change stream listener** or **event-driven pipeline** writes pre-aggregated summaries at write time.

### 3a. `daily_sales`

```json
{
  "_id": "2025-05-18",
  "date": "2025-05-18",
  "revenue": 142830.50,
  "order_count": 1102,
  "units_sold": 1489,
  "by_category": {
    "Electronics": { "revenue": 89200.00, "units": 610 },
    "Clothing":    { "revenue": 31450.00, "units": 520 },
    "Books":       { "revenue": 22180.50, "units": 359 }
  }
}
```

**Indexes:** `date` (range) — queries like "revenue last 30 days" are O(30) document reads.

### 3b. `product_sales_summary`

```json
{
  "_id": "prod_9k2m7p",
  "product_id": "prod_9k2m7p",
  "product_name": "Wireless Noise-Cancelling Headphones",
  "category": "Electronics",
  "total_units_sold": 8340,
  "total_revenue": 1084086.60,
  "sales_by_month": {
    "2025-04": { "units": 720, "revenue": 93592.80 },
    "2025-05": { "units": 614, "revenue": 79774.86 }
  },
  "last_updated": "2025-05-18T23:59:59Z"
}
```

**Indexes:**
| Field | Type | Reason |
|-------|------|--------|
| `category` | Standard | Filter trending products by category |
| `total_units_sold` | Range | Sort by best-sellers |
| `total_revenue` | Range | Revenue ranking |

### 3c. `user_purchase_summary` (for personalization / recommendations)

```json
{
  "_id": "usr_8a3f1c",
  "user_id": "usr_8a3f1c",
  "lifetime_spend": 843.50,
  "order_count": 7,
  "favorite_categories": ["Electronics", "Books"],
  "last_order_at": "2025-05-18T14:32:00Z"
}
```

**Indexes:** `lifetime_spend`, `last_order_at` — supports segmentation queries for marketing.

---

## 4. Updated `orders` Schema (Refactored)

The core schema is unchanged but adds a `analytics_synced` flag and `shard_key` hint:

```json
{
  "_id": "ord_7t4q9r",
  "user_id": "usr_8a3f1c",
  "created_at": "2025-05-18T14:32:00Z",
  "status": "shipped",
  "analytics_synced": true,
  "items": [
    {
      "product_id": "prod_9k2m7p",
      "product_name": "Wireless Noise-Cancelling Headphones",
      "category": "Electronics",
      "quantity": 1,
      "unit_price": 129.99,
      "subtotal": 129.99
    }
  ],
  "totals": { "grand_total": 147.99 }
}
```

> `category` added to each item — enables shard-local analytics rollups without cross-shard joins.

---

## 5. CAP Trade-off Summary

| Property | Initial Design | Refactored Design |
|----------|---------------|-------------------|
| **Consistency** | Strong (w: majority on orders) | Strong for transactional data; eventual for analytics summaries |
| **Availability** | Single replica set | Multi-shard replica sets, geo-distribution ready |
| **Partition Tolerance** | Limited | Sharding + replica failover handles network splits |
| **Query Performance** | Good for OLTP | OLTP unchanged; analytics queries now O(1)–O(days) instead of full-scan |
| **Write Throughput** | Single primary bottleneck | Linear scale-out via sharding |

---

## 6. Technology Summary

| Component | Technology | Role |
|-----------|-----------|------|
| Primary data store | MongoDB 7.x | Document store, sharding, replica sets |
| Full-text search | MongoDB Atlas Search / Elasticsearch | Product search |
| Analytics pipeline | MongoDB Change Streams + aggregation workers | Real-time summary updates |
| Cache layer | Redis (optional) | Hot product pages, session tokens |
