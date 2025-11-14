# Jira, Zephyr & Confluence: A QA Case Study for Flight Booking


This is a complete QA Case Study for the "Agile Travel" flight booking application.

The application under test was the "Agile Travel" website: https://travel.agileway.net/login

The project demonstrates the setup and execution of a full testing process using an industry-standard Atlassian toolset. The goal was to perform a full regression test to find critical bugs before release.

## Tools Used

* **Jira:** Project Management & Defect Reporting 

* **Zephyr Scale:** Test Case Design & Test Cycle Management 

* **Confluence:** Test Plan Documentation 

---

## Part 1: Test Plan & Requirements


The project began with creating a Test Plan in Confluence and defining 8 User Stories (Epics) in the Jira Backlog to cover the full scope.

<img width="878" height="408" alt="image" src="https://github.com/user-attachments/assets/44420fa6-f50c-40a4-a5b3-add47a925cca" />


## Part 2: Test Case Design (Zephyr Scale)

A comprehensive suite of 26 test cases was designed in Zephyr Scale, covering positive, negative, and UI scenarios. 

<img width="970" height="548" alt="image" src="https://github.com/user-attachments/assets/89fb4a79-2b49-410a-a1ed-52de0c9b43dc" />


This is an example of a step-by-step test case:

<img width="962" height="563" alt="image" src="https://github.com/user-attachments/assets/d419d627-19e7-4b0d-a5fc-5265ec994237" />


## Part 3: Test Execution & Results (Zephyr Scale)

A full regression test cycle ("Full Regression v1.0") was executed. The cycle revealed a 50% failure rate, identifying 13 critical defects.

<img width="688" height="323" alt="image" src="https://github.com/user-attachments/assets/6dcc0ec3-84ef-495a-9fde-6df10ae0b34e" />


## Part 4: Defect Reporting (Jira)

All 13 failed tests were linked to 13 unique, high-priority bug reports in Jira. This example shows a critical validation bug where the system accepted impossible (past) data.

<img width="888" height="535" alt="image" src="https://github.com/user-attachments/assets/693edee5-93ae-4a69-87a6-36064e9f87e1" />
