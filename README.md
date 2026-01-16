# 🗽 NYC Schools Analysis

This project explores real-world data from New York City's public school system, aiming to discover insights from school incidents, SAT scores, and differences between boroughs.

## Overview

The project is divided into four main parts. Each part contains the data sources, notebooks, and a summary including key findings.

### 🏫 [Incident Analysis](./incident_analysis)

Analyzes school safety reports from NYC public schools (2013-2016), exploring patterns in criminal and non-criminal incidents across different boroughs.

### 📋 [School Directory Exploration](./database_exploration)

Analyzes school directory data from NYC public schools to understand school distributions, types, and characteristics across the five boroughs.

### ⛁ [Database Exploration](./database_exploration)

Contains a notebook that explores the database schema and relationships between tables. Analysis includes school distribution across boroughs, English language learners, and support for special needs students.

### ➡️ [Basic ETL Pipeline](./database_population)

Contains a notebook that automates the process of populating the database with school directory data.
The pipeline ensures data integrity and consistency, handles data cleaning, and populates the data into a PostgreSQL database.

## Tools

* Python (Jupyter Notebooks)
* Data Analysis Tools (Pandas, NumPy, matplotlib)
* Google Sheets for initial exploration
* PostgreSQL for database management

## About

This project was created as part of an onboarding and training process at [webeet.io](https://www.webeet.io/).
