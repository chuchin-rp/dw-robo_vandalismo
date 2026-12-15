# Railway Robbery and Vandalism Data Warehouse (Mexico)

## Description
This project implements a Data Warehouse designed to store, transform, and analyze historical reports of railway robbery and vandalism across Mexico (2016–2026). Built on **Docker** and **PostgreSQL**, it organizes over 115,000 raw records (representing 133,648 total incident reports) into a three-layer architecture (`raw` $\rightarrow$ `staging` $\rightarrow$ `dw`) following a **Star Schema** for fast analytical querying.

## Architecture & Data Model
The database (`dw_robo`) is structured into three schemas:
* **`raw`**: Stores the original unedited records imported directly from `datos/robo_vandalismo.csv`.
* **`staging`**: Cleans, standardizes, and validates dates, geographic codes, and incident categories.
* **`dw`**: Implements the analytical Star Schema:
  * **Fact Table:** `dw.fact_robo_vandalismo` (metrics: `num_reportes`).
  * **Dimensions:**
    * `dw.dim_fecha` (date hierarchy: year, month, quarter, day).
    * `dw.dim_ubicacion` (state, municipality, railway line, kilometer marker).
    * `dw.dim_empresa` (railway concessionaire/company).
    * `dw.dim_incidente` (category: robbery vs. vandalism, incident type, complaint status).

## Technologies Used
* **PostgreSQL (v18):** Open-source relational database management system hosting the Data Warehouse.
* **Docker & Docker Compose:** Containerization platform to ensure reproducible deployment via `compose.yml`.
* **SQL (PL/pgSQL):** Schema definition, ETL transformations, and analytical queries (`dw_schema.sql`).
* **Railway Incident Dataset (`robo_vandalismo.csv`):** Historical railway safety and incident reports in Mexico.

## Installation
To get started with this project, follow these instructions:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/chuchin-rp/dw-robo_vandalismo/
   cd datawarehouse
   ```

2. **Build and run the Docker container:**
   ```bash
   docker compose up -d
   ```

3. **Verify the PostgreSQL database (`dw_robo`):**
   Ensure the container (`dw_robos_pg`) is up and running:
   ```bash
   docker ps
   ```

4. **Load the schema and run the ETL pipeline:**
   Execute `dw_schema.sql` and import `datos/robo_vandalismo.csv` into the `raw` layer so the `staging` and `dw` tables are populated:
   ```bash
   docker exec -i dw_robos_pg psql -U postgres -d dw_robo < dw_schema.sql
   ```

## Usage
Connect to the database via `psql` or any SQL client (DBeaver, pgAdmin):

```bash
docker exec -it dw_robos_pg psql -U postgres -d dw_robo
```
## Data Sources
* **Agencia Reguladora del Transporte Ferroviario (ARTF) / Datos Abiertos de México:** Historical records of robbery and vandalism in the Mexican railway system (`robo_vandalismo.csv`).

## Contributing
Contributions are welcome! Please follow these steps:
1. Fork the repository.
2. Create a new branch (`git checkout -b feature-branch`).
3. Make your changes and commit them (`git commit -m 'Add new feature'`).
4. Push to the branch (`git push origin feature-branch`).
5. Open a pull request.
