<<<<<<< HEAD
# TransitOps Smart Platform
=======

# TransitOps

**Smart Transport Operations Platform** — a centralized system for managing vehicles, drivers, trips, maintenance, and fuel/expenses, replacing spreadsheets and manual logbooks.

## Overview

Logistics teams often manage fleets through spreadsheets and paper logs, leading to scheduling conflicts, underutilized vehicles, missed maintenance, expired licenses, and poor cost visibility. TransitOps digitizes the full lifecycle — from vehicle registration to dispatch, maintenance, and fuel logging — while enforcing business rules automatically.

## Features

- 🔐 **Authentication & RBAC** — secure login, role-based access
- 📊 **Dashboard** — live KPIs (active/available vehicles, trips, fleet utilization %) with filters by type, status, and region
- 🚚 **Vehicle Registry** — master list with unique registration numbers, load capacity, odometer, cost, and status
- 👤 **Driver Management** — profiles with license category, expiry, safety score, and status
- 🗺️ **Trip Management** — create and dispatch trips with automatic validation
- 🔧 **Maintenance Workflow** — logging maintenance auto-updates vehicle status
- ⛽ **Fuel & Expense Tracking** — automatic operational cost rollup per vehicle
- 📈 **Reports & Analytics** — fuel efficiency, utilization, cost, and ROI, with CSV export

## User Roles

| Role | Responsibilities |
|---|---|
| **Fleet Manager** | Oversees fleet assets, maintenance, and operational efficiency |
| **Driver** | Creates trips, assigns vehicles/drivers, monitors active deliveries |
| **Safety Officer** | Tracks license validity, driver compliance, and safety scores |
| **Financial Analyst** | Reviews expenses, fuel consumption, maintenance costs, and profitability |

## Core Workflow

```
Register vehicle → Register driver → Create trip → Dispatch → Complete → Maintenance (if needed)
```

1. Register a vehicle (e.g. `Van-05`, max load 500 kg) — status `Available`
2. Register a driver (e.g. `Alex`) with a valid license — status `Available`
3. Create a trip: source, destination, vehicle, driver, cargo weight, distance
4. System validates cargo weight ≤ vehicle capacity before allowing dispatch
5. On dispatch, vehicle and driver both switch to `On Trip`
6. On completion (final odometer + fuel entered), both revert to `Available`
7. Creating a maintenance record switches the vehicle to `In Shop`, removing it from dispatch until closed
8. Reports update automatically from the latest trip and fuel data

## Business Rules

- Vehicle registration numbers must be unique
- Retired or In Shop vehicles never appear in dispatch selection
- Drivers with expired licenses or Suspended status cannot be assigned to trips
- A vehicle or driver already `On Trip` cannot be assigned to another trip
- Cargo weight must not exceed the vehicle's maximum load capacity
- Dispatch → vehicle & driver become `On Trip`
- Complete → vehicle & driver revert to `Available`
- Cancel (dispatched trip) → vehicle & driver restored to `Available`
- Active maintenance record → vehicle becomes `In Shop`
- Closing maintenance → vehicle restored to `Available` (unless retired)

## Entity Overview

| Entity | Status Values |
|---|---|
| **Vehicle** | Available, On Trip, In Shop, Retired |
| **Driver** | Available, On Trip, Off Duty, Suspended |
| **Trip** | Draft, Dispatched, Completed, Cancelled |

**Database entities:** Users, Roles, Vehicles, Drivers, Trips, Maintenance Logs, Fuel Logs, Expenses

## Reports

- Fuel Efficiency = Distance / Fuel
- Fleet Utilization (%)
- Operational Cost = Fuel + Maintenance
- Vehicle ROI = `(Revenue − (Maintenance + Fuel)) / Acquisition Cost`

## Deliverables

**Mandatory:** responsive UI, RBAC auth, vehicle/driver CRUD, trip management with validation, automatic status transitions, maintenance workflow, fuel/expense tracking, KPI dashboard, charts, CSV export

**Bonus:** PDF export, email reminders for expiring licenses, document management, search/filters/sorting, dark mode

---

*Built as part of an 8-hour hackathon challenge.*
>>>>>>> 7bae17dc0970e610f64f9cb3fab4981bcaa7dc66
