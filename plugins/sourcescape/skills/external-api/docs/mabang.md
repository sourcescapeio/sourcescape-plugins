# Mabang

Query the Mabang ERP API (read-only).

**Required env vars:** `MABANG_APP_KEY`, `MABANG_APP_TOKEN`

---

## Order Lookup

```bash
stc-ext mabang order <platformOrderId>
```

Example:
```bash
stc-ext mabang order CT-G2NQ1U7S
```

## Orders by Status

```bash
stc-ext mabang orders-by-status <status>
```

Returns orders from the last 7 days with the specified status.

Status codes:
- `1` - Pending
- `2` - Shipped
- `3` - Completed
- `4` - On Hold
- `5` - Cancelled

Example (get cancelled orders from last 7 days):
```bash
stc-ext mabang orders-by-status 5
```

## Raw API Call

For advanced queries, use the raw command:

```bash
stc-ext mabang raw <api> '<json-params>'
```

Example:
```bash
stc-ext mabang raw order-get-order-list-new '{"platformOrderIds": "CT-G2NQ1U7S", "allstatus": "1"}'
```

---

## Allowed APIs (Read-Only)

This tool only allows read-only operations. The following APIs are whitelisted:

| API | Description |
|-----|-------------|
| `order-get-order-list-new` | Get orders with filters |
| `order-get-order-detail` | Get order details |
| `order-get-order-info` | Get order info |
| `stock-get-stock-quantity` | Get stock quantity |
| `stock-get-stock-list` | Get stock list |
| `product-get-product-list` | Get product list |

### order-get-order-list-new Parameters

| Parameter | Description |
|-----------|-------------|
| `platformOrderIds` | Platform order ID(s), comma-separated |
| `status` | Order status (1-5) |
| `allstatus` | Set to "1" to search all statuses |
| `updateTimeStart` | Start time filter (YYYY-MM-DD HH:MM:SS) |
| `updateTimeEnd` | End time filter (YYYY-MM-DD HH:MM:SS) |
| `createDateStart` | Creation start time |
| `createDateEnd` | Creation end time |

---

## Credentials

Mabang credentials can be found in the database:

```sql
SELECT
  id,
  name,
  provider,
  provider_settings->>'appKey' as app_key,
  provider_settings->>'token' as token
FROM fulfillment_service_shop_config
WHERE provider = 'MABANG_V2'
LIMIT 10;
```
