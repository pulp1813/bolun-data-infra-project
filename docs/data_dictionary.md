# Data dictionary · NYC EMS response times

## Part 1 · About the project

**Project:** This app compares emergency medical service (EMS) response times across New York City's five boroughs from October 1, 2025, through September 30, 2026, inclusive.

**Source:** FDNY's [EMS Incident Dispatch Data](https://data.cityofnewyork.us/Public-Safety/EMS-Incident-Dispatch-Data/76xm-jjuj/about_data), published on NYC Open Data (dataset `76xm-jjuj`). [API endpoint](https://data.cityofnewyork.us/resource/76xm-jjuj.json).

**Coverage and refresh:** The source query returned 1,604,254 incident records for the study period. GitHub Actions is scheduled to run daily at 11:17 UTC. Each successful run replaces the three tables for this fixed period; the study dates do not move forward each day.

**Counting rules:** Count every incident when reporting volume. When reporting median total response time, use only incidents flagged `Y` by FDNY. The pipeline standardizes `RICHMOND / STATEN ISLAND` to `STATEN ISLAND`.

## Part 2 · The tables

### Table 1: `course.main.ems_nyc_sample`

**What it is:** The incident table. Use it for comparisons by ZIP code, time of day, or response stage, and for the median across all five boroughs combined. The table keeps its original name, but it now covers the full study period.

**One row is:** One EMS incident, identified by `incident_id`.  
**Built from:** `raw`, the records returned by the NYC Open Data API.

| Column | Type | Meaning and units |
|---|---|---|
| `incident_id` | VARCHAR | Unique incident identifier. Treat as text. |
| `incident_datetime` | TIMESTAMP | Date and time the incident was created in the EMS dispatch system. |
| `borough` | VARCHAR | Reported borough. The five NYC borough labels are `BRONX`, `BROOKLYN`, `MANHATTAN`, `QUEENS`, and `STATEN ISLAND`. |
| `zipcode` | VARCHAR | ZIP code of the incident location. Treat as text; it may be missing. |
| `dispatch_response_seconds_qy` | BIGINT | Seconds from incident creation to the first unit assignment. |
| `incident_travel_tm_seconds_qy` | BIGINT | Seconds from the first unit assignment to the first arrival on scene. |
| `incident_response_seconds_qy` | BIGINT | Total seconds from incident creation to the first arrival on scene. Divide by 60.0 to report minutes. |
| `valid_incident_rspns_time_indc` | VARCHAR | Whether FDNY considers the total response time valid: `Y` = valid; `N` = invalid. |

**Citywide median:** Filter to `valid_incident_rspns_time_indc = 'Y'` and calculate `MEDIAN(incident_response_seconds_qy) / 60.0` across individual incidents. Averaging the five borough medians does not give the citywide median.

### Table 2: `course.main.ems_borough_summary`

**What it is:** Incident volume and median total response time by borough.  
**One row is:** One reported borough across the full study period.  
**Built from:** `course.main.ems_nyc_sample`.

| Column | Type | Meaning and units |
|---|---|---|
| `borough` | VARCHAR | Reported borough. |
| `sample_incidents` | BIGINT | Count of all incidents in the borough during the study period, regardless of the validity flag. |
| `valid_incidents` | BIGINT | Count of incidents in the borough with total response time flagged `Y`. |
| `median_response_min` | DOUBLE | Median total response time among valid incidents in the borough, in minutes, rounded to two decimal places. |

**Percentage with valid response times:** For the full dataset, calculate `100.0 * SUM(valid_incidents) / SUM(sample_incidents)`. This gives each incident equal weight even when borough counts differ.

### Table 3: `course.main.ems_borough_day`

**What it is:** Daily incident counts by borough.  
**One row is:** One reported borough on one date with at least one recorded incident.  
**Built from:** `course.main.ems_nyc_sample`, using the date from `incident_datetime`.

| Column | Type | Meaning and units |
|---|---|---|
| `incident_day` | DATE | Calendar date the incident was created. |
| `borough` | VARCHAR | Reported borough. |
| `sample_incidents` | BIGINT | Number of incidents in that borough on that date, including incidents flagged `N`. |

Use this table for daily or monthly incident counts. To calculate response times by day or month, use the incident table instead.

## Part 3 · What this data can't tell you

1. The data covers one 12-month period. It supports comparisons between months within that period, but not year-over-year comparisons.
2. Median total response times describe only incidents flagged as valid. Report the valid count alongside the total count when comparing boroughs, because the share of valid records may differ.
3. The published tables contain incident ZIP codes but no neighborhood income data. They cannot establish whether lower-income neighborhoods experienced longer response times.

## Part 4 · Example questions it can answer

1. How did monthly EMS incident counts change in each borough during the study period? (`ems_borough_day`)
2. How many incidents had a valid total response time, and what percentage of all incidents was that? (`ems_borough_summary`)
3. Which boroughs had the highest and lowest median total response times, and what was the gap in minutes? (`ems_borough_summary`)
4. Across all five boroughs combined, what was the median total response time in minutes for incidents with valid response times? (`ems_nyc_sample`)