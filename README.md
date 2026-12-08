# PROG101_Clinic_Management_System_MARIAMA-_WURIE_905007009
# PROG101 – Community Clinic Essential Medicine Stock & Reorder Check System

**Module:** PROG101 – Principles of Programming Logic and Design  
**Institution:** Limkokwing University of Creative Technology – Sierra Leone  
**Department:** Information and Communication Technology  
**Semester:** Semester 01 (September 2026 – January 2027)  

---

## Overview
This repository contains the logical system design for a **Community Clinic Essential Medicine Stock & Reorder Check System** aimed at reducing preventable medicine stockouts and expiry wastage in primary health units across Sierra Leone. In accordance with assignment requirements, this project focuses on **problem analysis, computational thinking, algorithms, pseudocode, modular logic, and Flowgorithm flowcharts** (without production source code).

## Key Features of the Logical Design
* **Input Validation:** Rejects empty medicine names and negative unit or expiry-day entries.
* **Prioritized Decision Logic:** Evaluates expiry urgency (`<= 14 days`) first and low stock thresholds (`<= 20 units`) second via the `GetMedicineStatus` function.
* **Batch Loop Processing:** Iterates across any user-specified number of medicines using a `FOR` loop.
* **Session Audit Summary:** Tracks valid items inspected alongside counts of low-stock and near-expiry items.

## SDG, Open Source & Digital Public Goods Alignment
* **UN SDG 3 (Good Health and Well-being):** Supports reliable access to safe, non-expired essential medicines at the community level.
* **Open Source & DPG Principles:** Designed with open documentation, zero proprietary dependencies, and no personal patient data collection so local health teams and students can adapt or extend the workflow freely.

## Repository Contents
* `PROG101_Assignment1_Report.md` – Complete assignment report (rationale, algorithm, pseudocode, modular breakdown, and test scenarios).
* `ClinicMedicineStockCheck.fprg` – Flowgorithm flowchart file.
* `flowcharts/` – Exported PNG diagrams of the main program and `GetMedicineStatus` function.
