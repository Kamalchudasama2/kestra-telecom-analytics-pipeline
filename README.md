# Telecom Analytics Pipeline using Kestra

## Project Overview

This project demonstrates an end-to-end workflow orchestration pipeline built using Kestra.

The pipeline performs:
- API Integration
- Python Data Processing
- PostgreSQL Integration
- Chart Generation
- Automated Scheduling
- ETL Workflow Automation

---

## Technologies Used

- Kestra
- PostgreSQL
- Python
- Pandas
- Matplotlib
- Docker

---

## Workflow Architecture

1. Fetch API data
2. Process JSON data
3. Generate analytics
4. Create charts
5. Store data in PostgreSQL
6. Automate workflow execution

---

## Project Structure

```text
flows/
docker-compose.yml
README.md
```

---

## How to Run

### Start Services

```bash
docker compose up -d
```

### Open Kestra

```text
http://localhost:8080
```

---

## Features

- Workflow orchestration
- ETL automation
- API integration
- Scheduling with cron
- PostgreSQL integration
- Artifact generation

---

## Author

Kamal Chudasama