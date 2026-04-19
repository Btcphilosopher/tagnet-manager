# TagNet Manager

**Enterprise Digital Price Tag (ESL) Management Platform**

> Centralised control for electronic shelf labels across thousands of devices and multiple store locations. Real-time price updates, device health monitoring, POS/ERP integration, scheduling, and analytics — all in one platform.

---

## Architecture Overview

```
tagnet/
├── __init__.py         — Package init, version
├── core.py             — TagNetCore orchestrator (single entry point)
├── device_manager.py   — ESL registration, provisioning, heartbeats, health sweeps
├── price_update.py     — Atomic price pushes, batch ops, rollback, promotions
├── integration.py      — POS/ERP/catalog API connectors + CSV/JSON importer
├── scheduler.py        — Cron-style job scheduler (background thread)
├── analytics.py        — Device health, update performance, pricing analytics
├── db.py               — SQLAlchemy ORM models + session management
├── gui.py              — PySide6 dashboard (dark Anglo-futurist UI)
├── utils.py            — Config, logging, security, retry, export helpers
├── main.py             — Entry point (GUI / CLI / seed / report modes)
└── tests.py            — pytest unit tests for all core modules
```

---

## Requirements

- **Python 3.11+**
- **SQLAlchemy** (database ORM)
- **PySide6** (GUI, optional — CLI works without it)
- **pytest** (for running tests)

```bash
pip install sqlalchemy pyside6 pytest
```

---

## Quick Start

### 1 — Run the GUI (recommended)

```bash
# From the project root (parent of the tagnet/ directory):
python -m tagnet
```

This will:
1. Create a local SQLite database (`tagnet.db`)
2. Seed two stores, 8 devices, 8 products, and sample price updates
3. Open the PySide6 dashboard

### 2 — CLI demonstration

```bash
python -m tagnet --cli
```

Runs through the full workflow in the terminal:
- Store and device creation
- Heartbeat processing
- Price pushes (single and bulk)
- Batch rollback
- Analytics report
- Schedule creation and manual trigger

### 3 — Just seed data

```bash
python -m tagnet --seed
```

### 4 — Generate an operations report

```bash
python -m tagnet --report
# Output saved to: exports/operations_report_YYYYMMDD_HHMMSS.json
```

### 5 — Custom database URL

```bash
TAGNET_DB_URL=postgresql://user:pass@localhost/tagnet python -m tagnet
# or
python -m tagnet --db postgresql://user:pass@localhost/tagnet
```

---

## Configuration

All settings can be overridden via environment variables prefixed with `TAGNET_`:

| Variable | Default | Description |
|---|---|---|
| `TAGNET_DB_URL` | `sqlite:///tagnet.db` | Database connection string |
| `TAGNET_API_HOST` | `0.0.0.0` | API server bind address |
| `TAGNET_API_PORT` | `8000` | API server port |
| `TAGNET_DEFAULT_PROTOCOL` | `wifi` | Device communication protocol |
| `TAGNET_UPDATE_TIMEOUT_SECS` | `30` | Per-device push timeout |
| `TAGNET_MAX_RETRY_ATTEMPTS` | `3` | Retries before marking update failed |
| `TAGNET_BATCH_CHUNK_SIZE` | `50` | Devices per batch chunk |
| `TAGNET_OFFLINE_THRESHOLD_MINS` | `15` | Minutes before device marked offline |
| `TAGNET_BATTERY_LOW_THRESHOLD` | `15.0` | Battery % threshold for alerts |
| `TAGNET_SCHEDULER_TICK_SECS` | `10` | Scheduler poll interval |
| `TAGNET_LOG_LEVEL` | `INFO` | Logging level (DEBUG/INFO/WARNING/ERROR) |
| `TAGNET_EXPORT_DIR` | `exports` | Directory for report/CSV exports |

Or create a `tagnet_config.json` file and load it:

```python
from tagnet.utils import TagNetConfig
config = TagNetConfig.from_file("tagnet_config.json")
```

---

## Programmatic Usage

```python
from tagnet import TagNetCore, TagNetConfig

# Initialise
config = TagNetConfig.from_env()
core = TagNetCore(config=config)
core.start()

# --- Device Management ---

store = core.devices.create_store("London Flagship", "1 Oxford Street, W1D 1AN")
sid = store["store_id"]

# Register an ESL
device = core.devices.register_device(
    store_id=sid,
    serial_number="ESL-0001",
    label="Aisle 3 Shelf B",
    protocol="wifi",
)
# IMPORTANT: store device["auth_token"] securely — only shown once!

# Provision once physically mounted
core.devices.provision_device(device["device_id"], ip_address="192.168.10.5")

# Process a heartbeat (called by the device firmware)
core.devices.process_heartbeat(
    serial_number="ESL-0001",
    battery_level=87.4,
    firmware_version="2.1.0",
)

# --- Catalog ---

csv_data = """sku,name,current_price,category,stock_level
SKU-001,Organic Milk 2L,1.89,Dairy,120
SKU-002,Sourdough Loaf,2.49,Bakery,45
"""
result = core.integration.catalog.import_from_string(csv_data, fmt="csv")
print(result)  # {"created": 2, "updated": 0, "errors": []}

# --- Price Updates ---

# Single push
result = core.prices.push_price_to_device(
    device_id=device["device_id"],
    sku="SKU-001",
    new_price=1.69,
    changed_by="alice",
)

# Bulk push
updates = [
    {"device_id": device["device_id"], "sku": "SKU-001", "new_price": 1.59},
    # ... more devices
]
bulk = core.prices.push_bulk_update(updates, changed_by="alice")
print(bulk["batch_id"], bulk["success"], bulk["failed"])

# Rollback a batch
core.prices.rollback_batch(bulk["batch_id"])

# --- Scheduler ---

# Daily morning ERP sync at 06:00 on weekdays
schedule_id = core.scheduler.create_schedule(
    store_id=sid,
    name="Morning ERP Sync",
    schedule_type="erp_sync",
    cron_expression="0 6 * * 1-5",
    payload={"action": "erp_sync"},
)

# One-time promotional price push
from datetime import datetime, timedelta
core.scheduler.create_schedule(
    store_id=sid,
    name="Flash Sale 18:00 Friday",
    schedule_type="bulk_price",
    schedule_type_real="one_time",
    run_at=datetime(2025, 1, 31, 18, 0),
    payload={
        "action": "bulk_price",
        "updates": [
            {"device_id": device["device_id"], "sku": "SKU-002", "new_price": 1.99}
        ],
    },
)

# Trigger any schedule immediately
core.scheduler.trigger_now(schedule_id)

# --- Analytics ---

# Device health snapshot
health = core.analytics.device_health_summary()
print(health["online_rate_pct"])  # e.g. 92.3

# Update performance
perf = core.analytics.update_success_rate(days=7)
print(perf["success_rate_pct"])   # e.g. 96.1

# Full report
report = core.analytics.generate_operations_report(days=7)

# Export to JSON / CSV
path = core.analytics.export_operations_report(days=7)
log_path = core.analytics.export_update_log_csv(days=7)

# --- Cleanup ---
core.stop()
```

---

## Sample Device Workflows

### ESL Registration Flow

```
1. Admin registers device in TagNet (serial, store, protocol)
   → system generates auth_token (share with device firmware)

2. Technician mounts device, it connects to WiFi/BLE
   → Admin calls provision_device() with IP address

3. Device sends heartbeat every 5 minutes
   → process_heartbeat() updates battery, firmware, last_seen

4. TagNet pushes price update
   → device ACKs → UpdateLog status = "success"

5. Device battery drops below 15%
   → DeviceAlert raised → appears on dashboard
```

### Bulk Price Change Flow

```
1. Merchandiser uploads new price CSV
   → ProductCatalogImporter.import_csv() upserts products

2. Manager calls push_bulk_update() with device/SKU/price list
   → PriceUpdateEngine chunks into batches of 50
   → Each device receives the update payload
   → UpdateLog records each outcome

3. If any devices fail, rollback_batch(batch_id) restores previous prices

4. Scheduler creates a recurring job to re-push failures at night
```

### Promotion Workflow

```
1. Create Promotion record (percent discount, SKU list, date window)
2. Create one_time Schedule pointing to the promotion start time
3. On fire: apply_promotion() calculates promotional prices
4. Bulk push to all devices showing affected SKUs
5. Device displays "WAS £X  NOW £Y" from the display_data payload
6. On promotion end: scheduler fires rollback to restore base prices
```

---

## Running Tests

```bash
# From project root:
pytest tagnet/tests.py -v

# With coverage:
pip install pytest-cov
pytest tagnet/tests.py -v --cov=tagnet --cov-report=term-missing
```

Test categories:
- `TestCronExpression` — cron parser (wildcards, ranges, steps, next_run)
- `TestDeviceManager` — registration, provisioning, heartbeats, health sweeps, alerts
- `TestIntegration` — CSV/JSON import, ERP sync, product queries
- `TestPriceUpdate` — single push, bulk push, rollback, history
- `TestAnalytics` — health summary, success rate, category prices, store overview
- `TestScheduler` — create, list, delete, trigger schedules

---

## Database Schema

| Table | Purpose |
|---|---|
| `stores` | Retail locations |
| `devices` | ESL devices (serial, battery, firmware, status) |
| `products` | Product catalogue (SKU, price, stock) |
| `price_history` | Immutable log of every price change |
| `update_logs` | Per-device push attempt outcomes |
| `schedules` | Scheduled jobs (one-time + recurring) |
| `device_alerts` | Health alerts (battery_low, offline, etc.) |
| `promotions` | Promotional campaigns with discount rules |

---

## GUI Dashboard Tabs

| Tab | Contents |
|---|---|
| **Overview** | KPI cards (total/online/offline, alert count, success %), store table, alert feed |
| **Devices** | Filterable device table, heartbeat simulator, alert resolver |
| **Products** | Catalogue browser with category filter, inline price editor, ERP sync |
| **Price Push** | Single/bulk push form + live update queue with status colours |
| **Scheduler** | Create/delete/trigger schedules, cron expression input |
| **Analytics** | Update performance stats, avg prices by category, most-updated products |
| **Settings** | Config JSON viewer, export catalog/log buttons |

---

## Extending the Platform

**Custom transport (real WiFi/BLE driver):**
```python
from tagnet.price_update import BaseTransport

class MyBLETransport(BaseTransport):
    def push(self, device: dict, payload: dict, timeout: int = 30) -> bool:
        # Your BLE/GATT implementation here
        ...

core.prices._transport = MyBLETransport()
```

**Custom ERP connector:**
```python
import httpx
from tagnet.integration import ERPIntegration

class MyERPIntegration(ERPIntegration):
    def sync_stock_levels(self) -> dict:
        resp = httpx.get(f"{self._erp_url}/stock", headers={"X-Api-Key": self._api_key})
        resp.raise_for_status()
        # process and upsert ...
```

**Adding a new schedule handler:**
```python
def my_custom_handler(payload: dict) -> dict:
    # do work
    return {"status": "ok"}

core.scheduler.register_handler("my_custom_job", my_custom_handler)
```

---

## Licence

MIT — free to use, modify, and distribute.
