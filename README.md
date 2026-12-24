# AI-F26-Project-003-008-011-043
⚡ Smart Electricity Saver Autonomous AI Agent

1. Project Overview

Smart Electricity Saver Autonomous AI Agent is a Python based intelligent electricity management system designed to monitor electricity consumption, estimate electricity bills, identify excessive energy usage, and provide recommendations to reduce electricity costs.

The system uses both appliance information and actual electricity meter readings to analyze electricity consumption.

It automatically performs calculations, stores records, generates alerts, provides voice notifications, and updates the dashboard.

The application uses a desktop GUI and an offline SQLite database.

2. Project Objectives

1. Monitor electricity consumption.
2. Calculate appliance wise electricity usage.
3. Calculate actual electricity units using meter readings.
4. Estimate electricity bills.
5. Identify high electricity consumption.
6. Generate intelligent energy saving recommendations.
7. Provide voice alerts for important notifications.
8. Store electricity records in an SQLite database.
9. Generate electricity usage reports.
10. Help users reduce unnecessary electricity expenses.

3. Main Features

Appliance Management

• Add appliance information.
• Enter appliance name and wattage.
• Enter daily operating hours.
• Calculate estimated electricity consumption.

Electricity Meter Monitoring

• Enter previous meter reading.
• Enter current meter reading.
• Validate meter readings.
• Calculate consumed electricity units.
• Save meter reading history.

Automatic Bill Estimation

• Calculate electricity consumption.
• Apply the electricity unit rate.
• Estimate electricity expenses.
• Display calculated bill information.

AI Decision Engine

• Analyze electricity consumption.
• Identify excessive usage.
• Generate energy saving recommendations.
• Provide suggestions based on predefined intelligent rules.

Voice Alert System

• Generate voice notifications.
• Announce important warnings.
• Provide spoken electricity consumption updates.

Reports and Dashboard

• Display electricity information.
• Show consumption analysis.
• Generate usage reports.
• Display saved information from the database.

4. Technologies Used

Technology| Purpose
Python| Main programming language
Tkinter| Desktop graphical interface
SQLite| Database management
Matplotlib| Charts and visualization
Pyttsx3| Offline voice notifications
Datetime| Date and time management
OS| File and directory management

5. Project Architecture

The project contains eight connected Python modules.

1. main.py
   Main application, GUI, navigation, and automatic workflow.

2. database.py
   Database connection, table creation, and data storage.

3. appliances.py
   Appliance management and electricity usage calculations.

4. monitoring.py
   Electricity consumption monitoring and meter reading validation.

5. bill_estimator.py
   Electricity bill estimation and unit calculations.

6. decision_engine.py
   Intelligent analysis, warnings, and energy saving recommendations.

7. voice_alert.py
   Offline voice notifications and alerts.

8. reports.py
   Electricity usage reports and data visualization.

6. Directory Structure

Smart-Electricity-Saver-AI/
│
├── main.py
├── database.py
├── appliances.py
├── monitoring.py
├── bill_estimator.py
├── decision_engine.py
├── voice_alert.py
├── reports.py
│
├── requirements.txt
├── README.md
│
└── data/
    └── electricity.db

Note: The SQLite database is created by the application when the database initialization code runs. The data directory must exist or be created by the application.

7. Python Libraries

Install the required libraries:

python -m pip install matplotlib pyttsx3

The following modules are included with Python:

tkinter
sqlite3
datetime
os

These standard library modules do not need separate installation.

8. Installation Instructions

Step 1: Install Python

Download Python from:

https://www.python.org/downloads/

Make sure Python is available in the Windows PATH.

Step 2: Open Project Directory

Open PowerShell or VS Code terminal.

Navigate to the project folder:

cd "C:\Users\noors\OneDrive\Desktop\Smart-Electricity-Saver-AI"

Replace the path if your project folder is stored somewhere else.

Step 3: Create Virtual Environment

python -m venv .venv

Step 4: Activate Virtual Environment

.\.venv\Scripts\Activate.ps1

Step 5: Install Dependencies

python -m pip install matplotlib pyttsx3

Step 6: Run Application

python main.py

9. How the System Works

The application follows an automatic connected workflow.

       START APPLICATION
               |
               v
        MAIN GUI DASHBOARD
               |
               v
       ENTER APPLIANCE DATA
               |
               v
       ENTER METER READINGS
               |
               v
        VALIDATE INPUT DATA
               |
               v
        SAVE DATA IN SQLITE
               |
               v
       CALCULATE CONSUMPTION
               |
               v
         ESTIMATE BILL
               |
               v
       AI DECISION ENGINE
               |
               v
       GENERATE RECOMMENDATIONS
               |
               v
          VOICE ALERTS
               |
               v
       UPDATE REPORTS AND GUI
               |
               v
              END

10. Electricity Calculation Formulas

Appliance Electricity Consumption

Electricity consumption is calculated using:

Units = (Watts × Hours × Days) / 1000

Example:

An appliance uses 1000 watts for 5 hours daily for 30 days.

(1000 × 5 × 30) / 1000

= 150 kWh

Actual Meter Consumption

Consumed Units = Current Reading − Previous Reading

Example:

Previous Reading = 1200
Current Reading  = 1350

Consumed Units = 1350 − 1200

Result = 150 Units

Electricity Bill Estimation

Estimated Bill = Consumed Units × Unit Rate

Example:

Consumed Units = 150
Unit Rate = Rs. 60

Estimated Bill = 150 × 60

Result = Rs. 9,000

Note: This is a basic estimated bill. Taxes, fixed charges, and other adjustments are not included unless separately implemented.

Appliance estimates and actual meter readings are compared for analysis. They are not added together, which avoids double counting electricity consumption.

11. Database Management

The application uses SQLite for permanent local data storage.

Database location:

data/electricity.db

Main database tables:

Table| Purpose
appliances| Stores appliance information
usage_records| Stores electricity usage records
bills| Stores estimated bills
alerts| Stores generated alerts
meter_readings| Stores previous and current meter readings

Database operations include:

• Insert records.
• Retrieve records.
• Update records.
• Delete records.
• Maintain electricity history.

12. Automatic System Workflow

The system connects its modules to reduce manual work.

When the user enters the required information, the application processes the data through the connected modules.

The workflow includes:

1. Receive user input.
2. Validate appliance and meter information.
3. Store records in SQLite.
4. Calculate electricity consumption.
5. Estimate electricity expenses.
6. Analyze consumption using the decision engine.
7. Generate recommendations.
8. Provide voice notifications.
9. Refresh the dashboard and reports.

13. How to Run the Project

Open the project folder in VS Code.

Open the terminal and execute:

python main.py

The main GUI application will open.

Use the application to manage appliances, enter meter readings, calculate bills, and view electricity analysis.

14. GitHub Commands

Initialize Git:

git init

Check project changes:

git status

Add project files:

git add .

Commit changes:

git commit -m "Complete Smart Electricity Saver AI Agent"

Connect GitHub repository:

git remote add origin YOUR_GITHUB_REPOSITORY_URL

Push project to GitHub:

git branch -M main
git push -u origin main

For future updates:

git add .
git commit -m "Update project"
git push

15. Important Limitations

1. Electricity consumption estimates depend on the accuracy of user input.
2. Automatic monitoring works while the application is running.
3. The decision engine uses predefined intelligent rules rather than a trained machine learning model.
4. Bill calculations are estimates and may differ from the actual electricity bill.
5. Voice notifications require a working system audio output.

16. Future Improvements

• Real time smart meter integration.
• Machine learning based consumption prediction.
• Monthly electricity consumption forecasting.
• More advanced energy saving recommendations.
• Historical electricity comparison.
• Automated electricity usage notifications.
• Integration with IoT devices.

17. Project Conclusion

Smart Electricity Saver Autonomous AI Agent provides an intelligent approach to electricity consumption management.

It combines appliance management, actual meter readings, electricity bill estimation, database storage, decision making, voice alerts, and reporting in one desktop application.

The main purpose is to help users understand their electricity consumption, identify unnecessary energy usage, and make better electricity saving decisions.

Project Type: Artificial Intelligence and Automation

Programming Language: Python

Database: SQLite

Application: Desktop GUI

Execution: Offline Local Application