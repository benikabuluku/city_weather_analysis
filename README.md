# German flights & weather database
SQL database linking flights and weather data for German cities

## Project objectives

- Intergrated flights and weather & forecast data into a relational database
- Established relationshi between flights, airports, cities and forecasts
- Enable analysisof how weather conditions may impact flight activity
- Provide a clean, query-ready dataset for further exploration

## Database structure

### 1. 'airports'
- **Primary key:** 'iata'
- Stores airport information and links to cities

### 2. 'cities'
- **Primary key:** 'city_name'
- Store city-level information

### 3. 'flights'
- **Primary key:** 'flight_number'
- Contains glight data including departure and arrival airports

### 4. 'daily_forecast'
- **Primary key:** 'city_name', 'date'
- Stores daily weather data per city

### 5. 'forecast'
- **Primary key:** 'city_name', 'datetime'
- Stores hourly weather data per city

## Relationships (PK → FK)

- `airports.name` → `cities.city_name`  
- `cities.city_name` → `daily_forecast.city_name`  
- `daily_forecast.city_id` → `forecast.city_id`  
- `flights.departure_airport_iata` → `airports.iata`  
- `flights.arrival_airport_iata` → `airports.iata`

## Example Analysis Questions

- How does weather impact flight activity across cities?  
- Which cities have the highest number of flights over the 5-day period?  
- Are certain weather conditions associated with specific flight patterns?


## Tools & Skills

- **Python & Pandas**: importing CSVs, cleaning and structuring data, creating DataFrames  
- **SQL (MySQL)**: database design, table creation, relationships (PK/FK)  
- **Data modeling**: structuring relational data across multiple tables  
- **Data cleaning & preprocessing**: handling missing values and ensuring data integrity before database upload  
- **Analytical thinking**: linking datasets for meaningful insights



## Notes
- This database **links flight schedules with weather data** for German cities over 5 days.  
- Includes **3 airports** and **5 cities**.  
- This README documents the **structure and relationships**, not the actual data.


## Project file

- 'city_weather_analysis.sql' → SQL file containing all table definitions





