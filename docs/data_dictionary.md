# Data dictionary · NYC EMS response times

## Part 1 · About the project

**Project:** This app compares emergency medical service (EMS) response times across New York City's five boroughs. The current sample contains 200 incidents recorded on October 1, 2023, between 00:00:17 and 00:58:46.

**Source:** FDNY's [EMS Incident Dispatch Data](https://data.cityofnewyork.us/Public-Safety/EMS-Incident-Dispatch-Data/76xm-jjuj/about_data), published on NYC Open Data (dataset `76xm-jjuj`). [API endpoint](https://data.cityofnewyork.us/resource/76xm-jjuj.json).

**Refreshed:** GitHub Actions is scheduled to run daily at 11:17 UTC. Each successful run replaces the three tables. FDNY lists the source update frequency as annual, so a new pipeline run does not necessarily mean new incidents.

**Removed on purpose:** The API excludes incidents before October 1, 2023 and caps the sample at 200 records. Incidents with an invalid response time remain in incident counts but are excluded from response-time medians. The pipeline renames `RICHMOND / STATEN ISLAND` to `STATEN ISLAND` so the borough is counted consistently.

## Part 2 · The tables

### Table 1: `course.main.ems_nyc_sample`

**What it is:** The clean incident table. Use it to calculate statistics across individual incidents.  
**One row is:** One sampled EMS incident.  
**Built from:** `raw`, the records returned by the NYC Open Data API.

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| `incident_id` | VARCHAR | Unique identifier for the incident | Text ID | `78327772` |
| `incident_datetime` | TIMESTAMP | When the incident was created in the EMS dispatch system | Date and time | `2023-10-01 00:00:17` |
| `borough` | VARCHAR | Borough where the incident occurred | BRONX, BROOKLYN, MANHATTAN, QUEENS, STATEN ISLAND | `BRONX` |
| `zipcode` | VARCHAR | ZIP code of the incident location | Five-digit text code; may be missing | `10467` |
| `dispatch_response_seconds_qy` | BIGINT | Time from incident creation to the first unit assignment | Seconds | 20 |
| `incident_travel_tm_seconds_qy` | BIGINT | Time from the first unit assignment to the first arrival on scene | Seconds | 438 |
| `incident_response_seconds_qy` | BIGINT | Total time from incident creation to the first arrival on scene | Seconds | 458 |
| `valid_incident_rspns_time_indc` | VARCHAR | Whether FDNY considers the total response time valid | `Y` = valid; `N` = invalid | `Y` |

### Table 2: `course.main.ems_borough_summary`

**What it is:** Incident counts and median total response time by borough.  
**One row is:** One borough across the entire sample.  
**Built from:** `course.main.ems_nyc_sample`.

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| `borough` | VARCHAR | Borough represented by the row | One of the five NYC boroughs | `BROOKLYN` |
| `sample_incidents` | BIGINT | All sampled incidents in the borough, regardless of validity flag | Incident count | 42 |
| `valid_incidents` | BIGINT | Sampled incidents in the borough with a total response time flagged `Y` | Incident count | 37 |
| `median_response_min` | DOUBLE | Median total response time among those valid incidents | Minutes, rounded to two decimal places | 12.57 |

For a median across all five boroughs combined, use `course.main.ems_nyc_sample`, keep only rows where `valid_incident_rspns_time_indc = 'Y'`, and calculate `MEDIAN(incident_response_seconds_qy) / 60.0`. Averaging the five borough medians does not give the median across individual incidents.

### Table 3: `course.main.ems_borough_day`

**What it is:** Daily counts of sampled incidents by borough.  
**One row is:** One borough on one date represented in the sample.  
**Built from:** `course.main.ems_nyc_sample`, using the date from `incident_datetime`.

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| `incident_day` | DATE | Calendar date the incident was created | YYYY-MM-DD | `2023-10-01` |
| `borough` | VARCHAR | Borough where the incidents occurred | One of the five NYC boroughs | `MANHATTAN` |
| `sample_incidents` | BIGINT | Sampled incidents in that borough on that date, including those flagged `N` | Incident count | 57 |

## Part 3 · What this data can't tell you

1. All 200 incidents fall within the first hour of October 1, 2023. The sample cannot establish full-day incident totals or long-term response trends.
2. Only 188 of the 200 incidents have valid response times. The medians describe those 188 incidents, while the incident counts include all 200.
3. The published tables contain ZIP codes but no neighborhood income data. They cannot tell us whether lower-income neighborhoods experienced longer response times.

## Part 4 · Example questions it can answer

1. How many incidents were sampled in each borough on October 1, 2023? (`ems_borough_day`)
2. How many sampled incidents had a valid total response time, and what percentage of the sample was that? (`ems_borough_summary`)
3. Which boroughs had the highest and lowest median total response times, and what was the gap in minutes? (`ems_borough_summary`)
4. Across all five boroughs combined, what was the median total response time in minutes for incidents with valid response times? (`ems_nyc_sample`)