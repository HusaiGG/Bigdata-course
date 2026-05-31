# Chapter 2 - Synthetic Data Generation and PostgreSQL Loading

## Overview

This project generates synthetic personal data in Spanish (Mexico) using Faker (`es_MX`) and loads the information into PostgreSQL as part of the Big Data course activities.

## Technologies Used

* Python 3
* Faker
* Polars
* PostgreSQL
* pgAdmin
* GitHub

## Project Structure

```text
batch_generator.py
batch_2026-05-29.csv
Scripts/
README.md
```

## Features

* Generate synthetic user information.
* Create unique UUID identifiers.
* Export data to CSV format.
* Load data into PostgreSQL tables.
* Query data from the Golden Layer.

## Final Validation Query

```sql
SELECT *
FROM golden_layer.pii_data
LIMIT 10;
```

## Author

Husai Gonzalez
