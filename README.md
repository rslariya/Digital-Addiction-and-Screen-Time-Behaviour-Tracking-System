1. Introduction
In today's digital era, excessive screen usage has become a major concern affecting mental health, productivity, and social well-being. Applications such as social media, gaming, and streaming platforms contribute significantly to digital addiction among young users, particularly students.

The Digital Addiction and Screen Time Behaviour Tracking System is a relational database project designed to monitor and analyse user screen time, app usage, website visits, call logs, inactivity patterns, and app restrictions. The system is built using Oracle SQL and PL/SQL, covering all aspects of a complete DBMS implementation from schema design to advanced automation.

2. Problem Statement
With the rapid increase in smartphone and internet usage, individuals often lose track of time spent on applications, websites, and calls. Manual tracking is inefficient and unreliable. There is a need for an automated, database-driven system that can:

•	Store detailed usage logs with timestamps
•	Maintain user-device relationships across multiple devices
•	Track app activity and inactivity intervals
•	Generate daily summaries automatically
•	Support analytical queries for usage insights
•	Enable automation using PL/SQL triggers and stored procedures

3. Objectives
1.	Design a complete ER model for digital behaviour tracking.
2.	Convert ER diagrams into a normalized relational schema.
3.	Normalize database tables up to Third Normal Form (3NF).
4.	Implement all tables using SQL DDL (CREATE, ALTER, DROP).
5.	Populate tables using DML (INSERT, UPDATE, DELETE).
6.	Write analytical SELECT queries covering JOINs, subqueries, GROUP BY, HAVING.
7.	Create Views for reusable reporting.
8.	Implement Stored Procedures, Functions, Triggers, and Cursors using PL/SQL.
9.	Demonstrate exception handling for robust data management.

4. Scope of the Project
4.1 Functional Boundaries
•	User registration and device tracking
•	App usage monitoring with start/end timestamps
•	Website visit tracking with domain and category
•	Call log storage by device
•	App block management per user-device pair
•	Daily analytics generation via stored procedures
