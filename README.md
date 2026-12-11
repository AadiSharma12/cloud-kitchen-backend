# Cloud Kitchen Order & GST Invoice Backend

Backend foundation for a 12-outlet cloud-kitchen network converting customer carts into stateful orders, Indian GST-compliant invoices, and tax-accurate refunds.

## Features
- **12 Cloud Kitchen Outlets** seeded across Indian states with unique GSTINs.
- **Order State Machine**: `CREATED -> CONFIRMED -> PREPARING -> READY -> COMPLETED` (with guarded `CANCELLED` and `REFUNDED` transitions).
- **GST Compliance**: Sequential per-outlet financial-year invoice numbering (`OUT01/26-27/0001`) and automatic intra-state (`CGST + SGST`) vs inter-state (`IGST`) calculation.
- **Refund Handling**: Partial and full refunds with proportional GST tax reversal and over-refund protection.
- **End-to-End & Unit Tests**: `pytest` unit suite plus `Playwright` end-to-end user journey test.

## Setup & Execution
```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
playwright install chromium
alembic upgrade head
python -m app.seed
uvicorn app.main:app --reload

RUN TEST = pytest -v