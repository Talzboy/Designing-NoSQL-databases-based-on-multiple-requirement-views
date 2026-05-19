# Part 1: Initial NoSQL Schema Design — E-Commerce Application

## Model Choice: Document-Based (MongoDB-style)

A document model is chosen because:
- Products and orders have flexible, nested attributes that vary by category/type.
- The query patterns are entity-centric (look up a product, look up an order).
- JSON documents map naturally to REST API payloads, reducing serialization overhead.

---

## Collections and Schemas

### 1. `users`

```json
{
  "_id": "usr_8a3f1c",
  "email": "alice@example.com",
  "name": "Alice Martin",
  "password_hash": "bcrypt:$2b$...",
  "shipping_addresses": [
    {
      "label": "home",
      "street": "12 Rue de la Paix",
      "city": "Paris",
      "zip": "75002",
      "country": "FR"
    }
  ],
  "created_at": "2025-01-10T08:00:00Z"
}
```

**Indexes:**
| Field | Type | Reason |
|-------|------|--------|
| `email` | Unique | Login lookup |
| `created_at` | Range | Admin queries by signup date |

---

### 2. `products`

```json
{
  "_id": "prod_9k2m7p",
  "name": "Wireless Noise-Cancelling Headphones",
  "slug": "wireless-nc-headphones",
  "description": "Premium audio with 30h battery life.",
  "category": "Electronics",
  "tags": ["audio", "wireless", "bluetooth"],
  "price": 129.99,
  "currency": "EUR",
  "stock": 340,
  "attributes": {
    "brand": "SoundMax",
    "color": "Midnight Black",
    "weight_g": 250
  },
  "images": ["https://cdn.example.com/img/prod_9k2m7p_1.jpg"],
  "rating": { "avg": 4.6, "count": 1812 },
  "created_at": "2025-03-01T00:00:00Z",
  "updated_at": "2025-05-10T12:00:00Z"
}
```

**Indexes:**
| Field | Type | Reason |
|-------|------|--------|
| `slug` | Unique | URL-based product page lookup |
| `category` | Standard | Browse by category |
| `tags` | Multi-key | Tag-based filtering |
| `price` | Range | Price range filter |
| `name`, `description`, `tags` | Full-text | Search bar queries |
| `rating.avg` | Range | Sort by best-rated |

> **Design note:** `stock` is stored here for read performance. Writes use atomic `$inc` operations to avoid race conditions under high concurrency.

---

### 3. `orders`

```json
{
  "_id": "ord_7t4q9r",
  "user_id": "usr_8a3f1c",
  "status": "shipped",
  "created_at": "2025-05-18T14:32:00Z",
  "updated_at": "2025-05-19T09:00:00Z",
  "shipping_address": {
    "street": "12 Rue de la Paix",
    "city": "Paris",
    "zip": "75002",
    "country": "FR"
  },
  "items": [
    {
      "product_id": "prod_9k2m7p",
      "product_name": "Wireless Noise-Cancelling Headphones",
      "quantity": 1,
      "unit_price": 129.99,
      "subtotal": 129.99
    }
  ],
  "payment": {
    "method": "credit_card",
    "status": "captured",
    "transaction_id": "txn_4z8w2k"
  },
  "totals": {
    "subtotal": 129.99,
    "shipping": 5.00,
    "tax": 13.00,
    "grand_total": 147.99
  }
}
```

**Indexes:**
| Field | Type | Reason |
|-------|------|--------|
| `user_id` | Standard | Fetch all orders for a user |
| `status` | Standard | Filter by delivery status |
| `created_at` | Range | Time-range order history |
| `(user_id, created_at)` | Compound | User order history sorted by date |

> **Design note:** `product_name` and `unit_price` are **denormalized** into `items`. This preserves the order snapshot at purchase time — if the product price changes later, the order record remains accurate.

---

### 4. `sessions` (Key-Value pattern inside document store)

```json
{
  "_id": "sess_k1x5v2",
  "user_id": "usr_8a3f1c",
  "cart": [
    { "product_id": "prod_9k2m7p", "quantity": 2 }
  ],
  "expires_at": "2025-05-19T22:00:00Z"
}
```

**Indexes:**
| Field | Type | Reason |
|-------|------|--------|
| `expires_at` | TTL | Auto-delete expired sessions |
| `user_id` | Standard | Resume session by user |

---

## Entity Relationships

```
users  ──< orders >──< items >── products
  │                                  │
  └──< sessions (cart) >─────────────┘
```

- `orders.user_id` → references `users._id` (enforced at application layer)
- `items[].product_id` → references `products._id` (enforced at application layer)
- No foreign-key joins at DB level — document embedding keeps reads fast

---

## Scalability & Consistency Decisions

| Concern | Decision |
|---------|----------|
| **Throughput** | Horizontal sharding on `orders` using `user_id` as shard key — distributes writes evenly |
| **Product reads** | Products collection is read-heavy; use replica secondaries for reads |
| **Stock updates** | Atomic `findOneAndUpdate` with `$inc` prevents oversell |
| **Write concern** | Orders use `w: majority` write concern for durability; sessions use `w: 1` for speed |
| **Read concern** | Order status reads use `readConcern: "majority"` to avoid stale reads |
