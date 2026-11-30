# FoodWise — Hostel Food Wastage Analytics & Demand Prediction System

A full-stack database management system designed to help hostel kitchens monitor food consumption, track wastage, analyze meal trends, and estimate future food requirements.

**FoodWise** combines a Node.js and Express backend, MySQL database automation, and a responsive web-based dashboard to simplify hostel food management.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Problem Statement](#problem-statement)
3. [Objectives](#project-objectives)
4. [Key Features](#key-features)
5. [Application Screenshots](#application-screenshots)
6. [Technology Stack](#technology-stack)
7. [System Architecture](#system-architecture)
8. [Project Structure](#project-structure)
9. [Application Workflow](#application-workflow)
10. [Database Design](#database-design)
11. [Analytics and Prediction Module](#analytics-and-prediction-module)
12. [REST API Documentation](#rest-api-documentation)
13. [Installation and Setup](#installation-and-setup)
14. [Testing](#testing)
15. [Future Enhancements](#future-enhancements)
16. [Acknowledgements](#acknowledgements)
17. [Author](#author)

---

## Project Overview

FoodWise is a hostel food management and wastage analytics system that provides a centralized platform for recording meal information, monitoring student attendance, tracking food preparation and consumption, and analyzing food wastage.

The system uses MySQL triggers to automatically calculate food wastage whenever food preparation or consumption records are updated.

It also provides analytical reports, historical trend analysis, demand estimation, and audit logging to support better food management decisions.

## Problem Statement

Food wastage is a common challenge in hostel kitchens and institutional dining facilities.

Traditional manual record-keeping makes it difficult to:

- Maintain accurate records of food prepared and consumed.
- Estimate food requirements based on student attendance.
- Monitor daily and meal-wise food wastage.
- Identify recurring wastage patterns.
- Maintain a reliable history of database changes.

FoodWise addresses these challenges through database automation, centralized record management, and analytical reporting.

## Project Objectives

- Develop a centralized hostel food management system.
- Automate food wastage calculations using MySQL triggers.
- Maintain meal-wise student attendance records.
- Analyze food wastage across different meal categories.
- Generate historical and date-range-based reports.
- Estimate future food requirements using historical data.
- Maintain audit records of important database operations.

---

## Key Features

### 1. Dashboard

- Overview of total meals recorded.
- Total food wastage statistics.
- Average wastage per student.
- Total wastage log entries.
- Recent meal records.
- Average attendance by meal type.

### 2. Meal Management

- Create and manage meal records.
- Record breakfast, lunch, and dinner.
- Edit and delete existing meal records.
- View historical meal information.

### 3. Attendance Management

- Record the number of students attending each meal.
- Maintain meal-wise attendance information.
- View average, minimum, and maximum attendance.

### 4. Food Preparation and Consumption Tracking

- Record food prepared in kilograms.
- Record food consumed in kilograms.
- Automatically synchronize wastage records through database triggers.

### 5. Automated Wastage Calculation

- Calculate food wastage automatically.
- Maintain synchronized wastage records.
- Prevent negative wastage values through the implemented calculation logic.

### 6. Wastage Analytics

- View overall wastage statistics.
- Analyze wastage by meal type.
- Monitor daily wastage trends.
- Generate reports for selected date ranges.

### 7. Demand Prediction

- Generate automatic demand estimates using the database prediction procedure.
- Record manual or generated predictions.
- View and manage saved predictions.

### 8. Audit Logging

- Automatically record supported database operations.
- Maintain information about affected tables and records.
- View recent audit log entries.

### 9. Record Management

- Create, read, update, and delete supported records.
- Manage meal and prediction information through the dashboard.

---

## Application Screenshots

### Dashboard

![FoodWise dashboard](screenshots/dashboard.png)

The dashboard summarizes meal records, food wastage, average wastage per student, and attendance statistics.

### Add & Log — Meal Data Entry

![FoodWise meal data entry](screenshots/add-log.png)

This screen demonstrates the workflow for creating meals, recording attendance, and entering food preparation and consumption details.

### Wastage Report & Analytics

![FoodWise wastage report and analytics](screenshots/wastage-report.png)

The report presents food wastage analytics, including meal-wise comparisons and historical reporting.

### Demand Prediction

![FoodWise demand prediction](screenshots/predictions.png)

This screen shows the interface for generating and managing food demand estimates.

### Database Audit Log

![FoodWise database audit log](screenshots/audit-log.png)

The audit log displays recorded database operations and changes.

---

## Technology Stack

| Component                 | Technology                                       |
| ------------------------- | ------------------------------------------------ |
| Frontend                  | HTML5, CSS3, Vanilla JavaScript                  |
| Backend                   | Node.js                                          |
| Web Framework             | Express.js                                       |
| Database                  | MySQL 8.0                                        |
| Database Driver           | mysql2                                           |
| Environment Configuration | dotenv                                           |
| API Architecture          | REST API                                         |
| Development Tools         | Visual Studio Code, MySQL Workbench, Git, GitHub |

---

## System Architecture

FoodWise follows a three-layer architecture.

1. **Presentation Layer:** Provides the web dashboard and user interface.
2. **Application Layer:** Handles HTTP requests, validation, and business operations using Node.js and Express.
3. **Database Layer:** Stores application data and performs automated operations through MySQL triggers, views, and stored procedures.

### Architecture Diagram

```mermaid
flowchart TD
    A[User] --> B[Web Dashboard]
    B --> C[HTML CSS JavaScript]
    C --> D[Express.js REST API]
    D --> E[Input Validation]
    E --> F[MySQL Database]

    F --> G[Tables]
    F --> H[Triggers]
    F --> I[Views]
    F --> J[Stored Procedures]

    H --> K[Automatic Wastage Calculation]
    H --> L[Audit Logging]

    I --> M[Analytics and Reports]
    J --> N[Demand Predictions]

    M --> B
    N --> B
```

---

## Project Structure

```text
foodwise/
│
├── server.js
├── package.json
├── package-lock.json
├── .env.example
│
├── db/
│   ├── schema.sql
│   └── connection.js
│
├── utils/
│   └── validators.js
│
├── routes/
│   ├── meals.js
│   ├── attendance.js
│   ├── food.js
│   ├── wastage.js
│   └── predictions.js
│
├── public/
│   └── index.html
│
└── tests/
    ├── validators.test.js
    ├── schema.test.js
    └── routes.test.js
```

---

## Application Workflow

FoodWise provides a guided four-step workflow for recording meal information.

### Step 1: Create Meal

The user selects:

- Meal date
- Meal type (Breakfast, Lunch, or Dinner)

A new meal record is created in the database.

### Step 2: Record Attendance

The number of students attending the selected meal is recorded and associated with the meal ID.

### Step 3: Record Food Data

The user enters:

- Quantity of food prepared (kg).
- Quantity of food consumed (kg).

### Step 4: Automatic Wastage Calculation

MySQL triggers automatically calculate the wastage:

**Formula:**

```text
Food Wastage = Food Prepared - Food Consumed
```

The implemented calculation prevents negative wastage values.

The resulting information is stored in the `Wastage_Log` table and becomes available for analytics and reporting.

---

## Database Design

The project uses MySQL 8.0 as its relational database management system.

It contains seven main tables.

### Database Tables

| Table           | Purpose                                            |
| --------------- | -------------------------------------------------- |
| `Meal`          | Stores meal dates and meal types.                  |
| `Attendance`    | Stores the number of students attending each meal. |
| `Food_Prepared` | Stores the quantity of food prepared.              |
| `Food_Consumed` | Stores the quantity of food consumed.              |
| `Wastage_Log`   | Stores calculated food wastage records.            |
| `Prediction`    | Stores generated and manually entered predictions. |
| `Audit_Log`     | Maintains records of database operations.          |

### Important Database Constraints

- Primary keys uniquely identify records.
- Foreign keys maintain relationships between related tables.
- Unique constraints enforce one-to-one meal associations in attendance, preparation, consumption, and wastage records.
- The `Meal` table uses a unique combination of `meal_date` and `meal_type`.

### Database Views

FoodWise uses three SQL views for analytical operations.

| View                 | Purpose                                   |
| -------------------- | ----------------------------------------- |
| `vw_meal_summary`    | Provides summarized meal information.     |
| `vw_wastage_by_type` | Groups food wastage by meal type.         |
| `vw_daily_trend`     | Provides daily wastage trend information. |

### Database Triggers

MySQL triggers automate important database operations.

**Wastage calculation triggers:**

- `trg_calculate_wastage`
- Additional insert, update, and delete synchronization triggers for food preparation, consumption, and wastage records.

**Audit logging triggers:**

- `trg_audit_*` triggers record supported database changes in the `Audit_Log` table.

These triggers reduce the need for manual wastage calculations and help maintain consistent database records.

### Stored Procedures

| Stored Procedure                                     | Purpose                                                                          |
| ---------------------------------------------------- | -------------------------------------------------------------------------------- |
| `GetAutoPredictions()`                               | Generates automatic food demand estimates using historical database information. |
| `sp_wastage_report(start_date, end_date, hostel_id)` | Generates wastage reports for the specified parameters.                          |

---

## Analytics and Prediction Module

### Wastage Analytics

The analytics module helps users understand food wastage patterns through:

- Overall wastage statistics.
- Meal-type-based comparisons.
- Daily wastage trends.
- Date-range reports.
- Average, minimum, and maximum student attendance.

### Demand Prediction

FoodWise includes a database-driven prediction module using the `GetAutoPredictions()` stored procedure.

The procedure uses historical database information to generate automatic food demand estimates.

The system also supports manually entered or generated predictions and allows users to manage saved prediction records.

**Note:** The current prediction functionality is based on database-driven historical estimation. It should not be confused with a separately trained machine learning model.

---

## REST API Documentation

The backend exposes REST API endpoints through Express.js.

### Health Check

| Method | Endpoint  | Description                           |
| ------ | --------- | ------------------------------------- |
| GET    | `/health` | Checks server and MySQL connectivity. |

### Meal Management

| Method | Endpoint     | Description                 |
| ------ | ------------ | --------------------------- |
| GET    | `/meals`     | Retrieves all meal records. |
| GET    | `/meals/:id` | Retrieves a specific meal.  |
| POST   | `/meals`     | Creates a new meal.         |
| PUT    | `/meals/:id` | Updates an existing meal.   |
| DELETE | `/meals/:id` | Deletes a meal.             |

### Attendance Management

| Method | Endpoint          | Description                                   |
| ------ | ----------------- | --------------------------------------------- |
| GET    | `/attendance`     | Retrieves attendance records.                 |
| GET    | `/attendance/avg` | Retrieves attendance statistics by meal type. |
| POST   | `/attendance`     | Records or updates attendance.                |

### Food Management

| Method | Endpoint         | Description                        |
| ------ | ---------------- | ---------------------------------- |
| POST   | `/food/prepared` | Records food preparation quantity. |
| POST   | `/food/consumed` | Records food consumption quantity. |

### Wastage Management and Analytics

| Method | Endpoint           | Description                            |
| ------ | ------------------ | -------------------------------------- |
| GET    | `/wastage`         | Retrieves wastage records.             |
| GET    | `/wastage/summary` | Retrieves meal-type wastage summaries. |
| GET    | `/wastage/trend`   | Retrieves daily wastage trends.        |
| GET    | `/wastage/stats`   | Retrieves dashboard statistics.        |
| POST   | `/wastage/report`  | Generates a date-range wastage report. |
| GET    | `/wastage/audit`   | Retrieves recent audit log records.    |

### Prediction Management

| Method | Endpoint            | Description                           |
| ------ | ------------------- | ------------------------------------- |
| GET    | `/predictions/auto` | Generates automatic demand estimates. |
| GET    | `/predictions`      | Retrieves saved predictions.          |
| POST   | `/predictions`      | Saves a prediction.                   |
| PUT    | `/predictions/:id`  | Updates a saved prediction.           |
| DELETE | `/predictions/:id`  | Deletes a saved prediction.           |

---

## Installation and Setup

Follow these instructions to run FoodWise locally.

### Prerequisites

Install the following software:

- [Node.js](https://nodejs.org/) (v18 or later recommended)
- [MySQL Community Server 8.0](https://dev.mysql.com/downloads/mysql/)
- [MySQL Workbench](https://dev.mysql.com/downloads/workbench/)
- [Visual Studio Code](https://code.visualstudio.com/)

### Step 1: Clone the Repository

```bash
git clone https://github.com/ram-labs1/foodwise-intelligent-food-management.git
```

Navigate to the project directory:

```bash
cd foodwise-intelligent-food-management
```

### Step 2: Create the Database

Open MySQL Workbench or MySQL Command Line Client and execute:

```sql
CREATE DATABASE foodwise_db;
```

### Step 3: Import the Database Schema

Import the SQL schema from the project directory.

Using MySQL Command Line:

```bash
mysql -u root -p foodwise_db < db/schema.sql
```

Alternatively, open `db/schema.sql` in MySQL Workbench and execute it after selecting the `foodwise_db` database.

The schema contains the database tables, triggers, views, stored procedures, and sample data.

### Step 4: Configure Environment Variables

Create a `.env` file in the root project directory using `.env.example` as the template.

Example configuration:

```env
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASS=your_password
DB_NAME=foodwise_db
```

Replace `your_password` with your actual MySQL password.

Do not upload your `.env` file or database credentials to GitHub.

### Step 5: Install Dependencies

```bash
npm install
```

### Step 6: Run Project Checks

```bash
npm run check
npm test
```

### Step 7: Start the Application

```bash
npm start
```

For development mode, if configured:

```bash
npm run dev
```

### Step 8: Open the Application

Open your browser and visit:

```text
http://localhost:3000
```

The FoodWise dashboard should now be accessible.

---

## Testing

The project includes automated tests for different application components.

| Test File            | Purpose                                     |
| -------------------- | ------------------------------------------- |
| `validators.test.js` | Tests input validation functionality.       |
| `schema.test.js`     | Checks SQL schema and database constraints. |
| `routes.test.js`     | Tests route and user-interface contracts.   |

### Available Commands

```bash
npm run check
```

Checks JavaScript syntax.

```bash
npm test
```

Runs the automated test suite.

Manual testing is also used to verify application workflows, database operations, automatic wastage calculation, and dashboard functionality.

---

## Future Enhancements

The following improvements can be considered for future development:

- Integration of machine learning models for more advanced food demand prediction.
- Interactive visual analytics and additional reporting options.
- Role-based authentication for administrators and kitchen staff.
- Multi-hostel support with centralized reporting.
- Exporting reports to PDF and Excel.
- Automated alerts for unusually high food wastage.
- Cloud deployment and centralized database hosting.

---

## Acknowledgements

This repository is an extended and customized version of an existing FoodWise project.

Original project contributors:

- Navjot Singh
- Shaina Gera
- Moksh

Their original work is acknowledged. Please refer to the repository's existing licence and attribution information for applicable usage terms.

---

## Author

**Ram Chaturvedi**

B.Tech Computer Science and Engineering

GitHub: [ram-labs1](https://github.com/ram-labs1)

---

**FoodWise — Making Hostel Food Management More Efficient Through Database Automation and Analytics.**
