## Flight Demand & Booking Channel Analytics

## 1. Project Overview

Airline performance is influenced by several interconnected factors, including passenger demand, route activity, seasonal travel patterns and the channels through which customers make reservations.

This project examines these factors using a dataset of 50,000 flight records to understand how booking activity varies across airlines, routes, months, seasons and booking channels.

Using SQLite and Python, the analysis transforms raw flight data into meaningful business insights. The focus is on identifying demand patterns, comparing airline activity and understanding how customers interact with different booking channels.

Beyond presenting numerical results, the project considers how the findings can inform airline decisions relating to capacity allocation, seasonal planning, commercial strategy and digital booking operations.

## 2. Business Questions and Analytical Objectives

The analysis is structured around four business questions. Each question addresses a different aspect of airline commercial activity.

## 2.1 Airline Performance

**Which airlines record the highest flight activity and generate the greatest volume of booked seats?**

This analysis compares airlines using flight-record volume and total booked seats. It aims to identify differences in booking activity and demonstrate why multiple performance indicators are necessary when evaluating airlines.

## 2.2 Route Demand Analysis

**Which origin-to-destination routes attract the highest passenger booking volumes?**

This section examines booked-seat demand across different routes to identify destinations with relatively high booking activity. The findings can help airlines identify routes that warrant closer attention when reviewing capacity allocation and scheduling decisions.

## 2.3 Monthly and Seasonal Demand Patterns

**How does flight activity and booked-seat demand vary across different months and seasons?**

This analysis investigates changes in booking activity throughout the year. It distinguishes between periods with high flight-record volumes and those with high booked-seat demand, providing insights relevant to seasonal planning, revenue forecasting and capacity management.

## 2.4 Booking Channel Performance

**Which booking channels account for the largest share of flight records and booked seats?**

This analysis compares booking activity across websites, mobile applications, travel agents and corporate channels. It seeks to understand the relative contribution of each channel and identify where customer booking activity is most concentrated.

## 3. Technology Stack

The project combines database querying with Python-based data analysis and visualisation.

| Technology | Application |
|---|---|
| SQLite | Database management and SQL-based analysis |
| DB Browser for SQLite | Database inspection and query execution |
| Python | Data processing and analytical scripting |
| Pandas | Data loading, manipulation and aggregation |
| Matplotlib | Chart creation and visualisation |
| Seaborn | Statistical data visualisation |
| GitHub | Project hosting, documentation and version control |

## 4. Dataset Description

The project uses a Kaggle flight-demand dataset containing 50,000 records and 41 columns.

The dataset captures several dimensions of airline activity, including:

- **Airline Information:** Airline names and aircraft details.
- **Route Information:** Flight origins, destinations, route distances and durations.
- **Capacity and Demand:** Available seat capacity, booked seats, occupancy and overbooking indicators.
- **Pricing Information:** Ticket prices and ticket classes.
- **Time-Based Information:** Flight dates, months and seasonal classifications.
- **Booking Information:** Booking channels, booking types and customer loyalty indicators.
- **External Factors:** Weather and economic indicators.

## 4.1 Data Interpretation

An important consideration in this analysis is the structure of the dataset. Each row represents a flight record and should not automatically be interpreted as an individual passenger or ticket transaction.

Accordingly, metrics such as flight-record volume and booked-seat totals are treated as separate measures. This distinction is maintained throughout the analysis to avoid drawing misleading conclusions.

## 5. Project Organisation

The repository is organised to separate the original dataset, SQL queries, Python scripts and analytical outputs.

```text
Flight-Demand-Revenue-Analytics/
│
├── data/
│   ├── flight_demand.csv
│   └── flight_demand.db
│
├── sql/
│   ├── 01_database_exploration.sql
│   ├── 02_airline_analysis.sql
│   ├── 03_route_demand.sql
│   └── 04_seasonal_demand.sql
│
├── scripts/
│   └── booking_channel_analysis.py
│
├── visualisations/
│   ├── 05_booking_channels.png
│   └── q5_booking_channels.csv
│
├── README.md
└── requirements.txt
```

## 6. Analytical Findings

The following findings summarise the results obtained from the SQL queries and Python analysis.

## 6.1 Airline Performance

United recorded the highest total number of booked seats, with **1,540,456 seats across 7,340 flight records**.

Emirates recorded the highest flight-record volume, with **7,350 records**, although its total booked seats were slightly below United's.

This difference illustrates why flight-record volume alone is insufficient when comparing airline performance. An airline may record more flight activity without necessarily generating the highest aggregate booking volume.

**Business Insight:** Airline performance assessments should consider multiple indicators, particularly flight activity and booked-seat demand, to provide a more balanced picture of commercial activity.

## 6.2 Route Demand

The Los Angeles–Bangkok route recorded the highest booked-seat demand among the displayed query results, with **1,056,012 booked seats across 5,000 flight records**.

Other routes featuring prominently in the results included:

- Sydney–Dubai
- Dubai–London
- Toronto–Amsterdam
- Tokyo–Los Angeles

These findings highlight routes with substantial booking activity within the dataset.

**Business Insight:** Routes with consistently high booking volumes may warrant closer examination when airlines review aircraft deployment, available seat capacity and flight scheduling.

## 6.3 Monthly and Seasonal Demand

The monthly analysis identified July as the month with the highest booked-seat demand, recording **1,004,956 booked seats**. December followed closely with **1,003,349 seats**.

At the seasonal level, Autumn recorded the highest aggregate booked-seat demand, with **2,969,562 seats**. However, Summer recorded the highest number of flight records.

This distinction is particularly important because the period with the highest flight activity does not necessarily correspond with the period generating the highest booked-seat volume.

**Business Insight:** Monthly and seasonal demand patterns can help airlines anticipate fluctuations in travel activity, improve capacity planning and develop pricing and promotional strategies around periods of changing demand.

## 6.4 Booking Channel Performance

The Python analysis identified the Website as the leading booking channel in terms of both flight-record volume and total booked seats.

| Booking Channel | Flight Records | Total Booked Seats |
|---|---:|---:|
| Website | 22,347 | 4,678,435 |
| App | 14,982 | 3,141,863 |
| Agent | 7,606 | 1,601,378 |
| Corporate | 5,065 | 1,060,952 |

The Website accounted for the largest share of recorded booking activity, followed by the mobile application. Agent and Corporate channels recorded comparatively lower volumes.

**Business Insight:** Digital platforms represent important booking channels within the dataset. Airlines may benefit from examining customer engagement across their websites and mobile applications to identify opportunities to improve the digital booking experience and strengthen direct booking activity.

## 7. Business Recommendations

The findings provide several considerations for airline management and commercial planning.

## 7.1 Airline Performance Monitoring

Airlines should evaluate performance using both flight-record volume and booked-seat demand. Relying on a single indicator may overlook important differences in booking activity across airlines.

## 7.2 Route and Capacity Planning

Routes with substantial booked-seat demand should receive attention during scheduling and capacity reviews. Airlines can investigate whether existing seat capacity adequately reflects the demand observed across their routes.

## 7.3 Seasonal Demand Management

Historical monthly and seasonal patterns can support demand forecasting and operational planning. Airlines can use these insights when reviewing flight frequency, aircraft deployment, staffing requirements and promotional activities.

## 7.4 Digital Booking Channel Development

The strong representation of website and mobile application bookings suggests that digital channels deserve continued commercial attention. Airlines should evaluate the performance of these platforms and identify opportunities to improve customer experience and booking conversion.

## 8. Project Limitations and Data Considerations

The analysis is subject to the scope and limitations of the supplied dataset.

The following considerations are important when interpreting the findings:

- Each observation represents a flight record, not an individual passenger or ticket transaction.
- Booked-seat totals represent the values recorded in the dataset and should not be treated as independently verified passenger counts.
- Booking activity and estimated commercial performance should not automatically be interpreted as actual recognised airline revenue.
- The findings reflect the dataset under examination and should not be generalised to the entire aviation industry.
- The analysis identifies patterns and associations but does not establish causal relationships.
- The results depend on the accuracy and consistency of the information supplied in the original dataset.

These limitations are considered when drawing conclusions and formulating business recommendations.

## 9. How to Run the Project

## 9.1 Step 1: Obtain the Repository

Clone the repository to your local computer:

```bash
git clone https://github.com/YOUR-USERNAME/Flight-Demand-Revenue-Analytics.git
```

Replace `YOUR-USERNAME` with your GitHub username.

Alternatively, download the repository as a ZIP file from GitHub.

## 9.2 Step 2: Access the SQLite Database

Open `data/flight_demand.db` using DB Browser for SQLite.

Navigate to the **Execute SQL** tab to inspect and execute the queries.

The SQL analysis files are organised as follows:

1. `01_database_exploration.sql`
2. `02_airline_analysis.sql`
3. `03_route_demand.sql`
4. `04_seasonal_demand.sql`

## 9.3 Step 3: Install Python Dependencies

Ensure Python is installed on your computer.

Open a terminal in the main project directory and execute:

```bash
py -m pip install -r requirements.txt
```

This installs the Python libraries required to run the analysis.

## 9.4 Step 4: Execute the Python Analysis

Run the booking channel analysis script:

```bash
py scripts/booking_channel_analysis.py
```

The script analyses booking channel performance and generates the following outputs in the `visualisations/` directory:

- `05_booking_channels.png`: Visual representation of booking channel performance.
- `q5_booking_channels.csv`: Aggregated booking channel results.

## 10. Skills Demonstrated

This project demonstrates practical application of the following data analytics skills:

- **SQL and Database Analysis:** Querying, filtering, grouping and aggregating structured data using SQLite.
- **Python Data Analysis:** Loading, manipulating and analysing datasets using Pandas.
- **Exploratory Data Analysis:** Investigating data structure, distributions and demand patterns.
- **Data Visualisation:** Communicating analytical findings through charts and graphical representations.
- **Business Intelligence:** Translating numerical results into commercially relevant observations.
- **Analytical Problem-Solving:** Investigating business questions using structured data analysis.
- **Technical Documentation:** Organising project files and documenting analytical processes using GitHub Markdown.

## 11. Conclusion

This project demonstrates how SQL and Python can be applied together to investigate airline demand and booking activity from different business perspectives.

The analysis highlights differences in airline booking volumes, identifies routes with substantial demand, examines monthly and seasonal travel patterns, and evaluates the contribution of different booking channels.

More importantly, the findings illustrate how structured data analysis can support decisions involving airline capacity, scheduling, seasonal planning and digital commercial operations.

The project reflects a practical approach to business analytics: starting with raw data, investigating relevant business questions, interpreting the results and translating those findings into recommendations that can inform decision-making.
