# Wind Farm ADM/ART Database (Synthetic SCADA Project)

## Overview
Built a mini wind farm database to mimic ADM/ART workflows:
- ETL pipeline from CSV (SCADA, alarms, turbine master) into SQLite
- Daily availability calculation from SCADA status codes
- Monthly energy + availability reports using SQL joins
- Top 10 downtime contributors from alarm logs

## Database schema
- turbine(turbine_id, name, capacity_kw, farm_id, ...)
- scada(scada_id, turbine_id, ts, wind_speed_ms, power_kw, status_code, ...)
- alarm(alarm_id, turbine_id, alarm_code, system, start_time, end_time, severity)
- availability(turbine_id, date, technical_avail_pct)

## Key SQL analyses
- Daily availability per turbine:
  - availability = % of 10-min intervals in NORMAL/CURTAILED state
- Monthly energy + average availability using joins
- Top downtime contributors by alarm system and code

- "ADM database issues":
  - Designed schema, added basic validation checks and data quality queries.
- "Ensure ART database inputs are correct":
  - Implemented range checks (negative wind/power), foreign-key checks, and availability sanity checks.
- "Experience in SQL Database":
  - Wrote aggregation, time-based grouping, and join queries on SQLite.

