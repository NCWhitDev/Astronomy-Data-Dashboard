Source: https://exoplanetarchive.ipac.caltech.edu/docs/program_interfaces.html

# Exoplanet Atlas

A full-stack dashboard that ingests live exoplanet data from NASA's public Exoplanet Archive, stores it in PostgreSQL, and serves it through a custom REST API to an interactive React frontend including a custom-built star map visualization of every confirmed planet's discovery year, distance from Earth, and radius.

**Live data. Real astronomy. Built from scratch.**

---

## Overview

Exoplanet Atlas pulls data from [NASA's Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/), normalizes and stores it in PostgreSQL, and exposes it through a REST API with filtering, sorting, and pagination. The React frontend visualizes the full dataset 6,000+ confirmed exoplanets through a custom scatter-plot "star map," aggregate statistics charts, and a searchable, sortable catalog table.

The design is themed around a real observatory convention: astronomers use dim red light at night to protect their eyes' dark adaptation, which is where the dashboard's accent color comes from.

## Architecture

```
NASA Exoplanet Archive (TAP API)
        │
        ▼
Python ingestion script  ──►  PostgreSQL (Docker)
                                    │
                                    ▼
                          Node/Express REST API
                                    │
                                    ▼
                          React + Vite frontend
```

## Features

- **Automated data ingestion** — pulls exoplanet records from NASA's public TAP API and upserts them into PostgreSQL, with run logging for observability
- **REST API** — endpoints for paginated/filtered/sorted planet listings, single-planet lookups, a random sample endpoint, and aggregate statistics
- **Interactive star map** — a custom SVG visualization plotting every planet by discovery year, distance from Earth (log scale), radius, and discovery method
- **Aggregate charts** — discoveries over time and a breakdown by discovery method, built with Recharts
- **Searchable catalog** — full data table with name search, discovery-method filtering, column sorting, and pagination

## Tech Stack

| Layer | Technology |
|---|---|
| Data ingestion | Python, `requests`, `psycopg2` |
| Database | PostgreSQL (via Docker) |
| API | Node.js, Express, `pg` |
| Frontend | React, Vite, Recharts |
| Data source | [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/) (TAP service) |

## Author

Developed by N. Connor Whitaker
