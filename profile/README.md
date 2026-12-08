<div align="center">
  <h1>Factastic Four</h1>
  <p><b>Database projects for STADVDB at De La Salle University.</b></p>
  <p><em>Yes, there are five of us. We never said we could COUNT(*).</em></p>

  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white" alt="Svelte" />
  <img src="https://img.shields.io/badge/htmx-3366CC?style=flat-square&logo=htmx&logoColor=white" alt="htmx" />
</div>

---

## Projects

### Distributed database and transaction management (MCO2)

Three MySQL nodes with replication and recovery that we wrote ourselves, plus a web app for
crashing nodes on purpose.

<p align="center">
  <img src="./diagrams/arch.svg" width="100%"
       alt="Three nodes: central holds all months, two fragments hold half each" />
</p>

- 300,000 NYC taxi trips, split by pickup month with a full copy on the central node
- Lazy multi-master replication through a transactional outbox
- All four isolation levels tested; all 27 failure runs passed and converged
- Built with Go, MySQL 8, htmx and Docker Compose

<details>
<summary><b>How a write travels</b></summary>
<br />

<p align="center">
  <img src="./diagrams/update-flow.svg" width="100%"
       alt="Write and replication flowchart" />
</p>

</details>

<details>
<summary><b>Two writes at once</b></summary>
<br />

<p align="center">
  <img src="./diagrams/conflict-sequence.svg" width="60%"
       alt="Sequence diagram of a version tie that central wins" />
</p>

</details>

<details>
<summary><b>When a node goes down</b></summary>
<br />

<p align="center">
  <img src="./diagrams/recovery.svg" width="100%"
       alt="Recovery state diagram" />
</p>

</details>

### Query processing in a data warehouse (MCO1)

NYC Green Taxi trips loaded into a star schema, with reports you can roll up, drill down,
slice and dice.

- Python ETL into PostgreSQL 16
- FastAPI backend with a Svelte dashboard
- Query tuning with indexes, rewrites and `EXPLAIN ANALYZE`

<details>
<summary><b>The star schema</b></summary>
<br />

<p align="center">
  <img src="./diagrams/erd-schema.svg" width="100%"
       alt="Star schema: fact_trip joined to eight dimension tables" />
</p>

</details>

<details>
<summary><b>From Parquet to warehouse</b></summary>
<br />

<p align="center">
  <img src="./diagrams/etl-pipeline.svg" width="100%"
       alt="ETL pipeline: extract, transform, load" />
</p>

</details>

<details>
<summary><b>Summary tables</b></summary>
<br />

<p align="center">
  <img src="./diagrams/summary-tables.svg" width="80%"
       alt="Columns of the materialized views mv_trip_a to mv_trip_e" />
</p>

</details>

## The team

<div align="center">
<table>
  <tr>
    <td align="center"><a href="https://github.com/AmaneKai"><img src="https://github.com/AmaneKai.png?size=160" width="80" alt="AmaneKai" /><br /><sub><b>AmaneKai</b></sub></a></td>
    <td align="center"><a href="https://github.com/PieIsSpy"><img src="https://github.com/PieIsSpy.png?size=160" width="80" alt="PieIsSpy" /><br /><sub><b>PieIsSpy</b></sub></a></td>
    <td align="center"><a href="https://github.com/pring-nt"><img src="https://github.com/pring-nt.png?size=160" width="80" alt="pring-nt" /><br /><sub><b>pring-nt</b></sub></a></td>
    <td align="center"><a href="https://github.com/Master9x3r4n"><img src="https://github.com/Master9x3r4n.png?size=160" width="80" alt="Master9x3r4n" /><br /><sub><b>Master9x3r4n</b></sub></a></td>
    <td align="center"><a href="https://github.com/alittletotheleft"><img src="https://github.com/alittletotheleft.png?size=160" width="80" alt="alittletotheleft" /><br /><sub><b>alittletotheleft</b></sub></a></td>
  </tr>
</table>
</div>

---

<div align="center"><sub>Our repositories are private. COMMIT responsibly.</sub></div>

