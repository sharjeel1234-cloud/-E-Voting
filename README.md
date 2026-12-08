markdown
# Cryptographic E-Voting System

A secure, full-stack electronic voting platform designed to ensure voter privacy, ballot integrity, and tamper-proof election results using cryptographic hashing and encryption protocols.

## Overview
Traditional electronic voting systems often face challenges regarding data manipulation and unauthorized access. This project implements a multi-layered security architecture combining **SHA-256 cryptographic hashing**, role-based access control, and relational database integrity to provide a transparent and verifiable voting workflow.

## Key Features
* **Cryptographic Ballot Security:** Uses SHA-256 hashing to verify ballot integrity and prevent unauthorized tampering or duplicate voting.
* **Role-Based Authentication:** Separate, secure portals for **Administrators** (candidate setup, election monitoring, result publishing) and **Voters** (identity verification, secure ballot casting).
* **Real-Time Result Verification:** Automated, auditable vote tallying with instant result generation upon election closure.
* **Responsive User Interface:** Clean, accessible web interface built for seamless voting across desktop and mobile devices.

## Tech Stack
* **Backend & Security Logic:** Python, PHP
* **Database:** MySQL (Relational Database Design)
* **Frontend:** HTML5, CSS3, JavaScript

## System Architecture
1. **Authentication Layer:** Validates voter credentials and checks eligibility status in MySQL before issuing a single-use voting session.
2. **Encryption & Hashing Layer:** Converts cast votes into cryptographic hashes so individual choices remain anonymous while keeping the ledger verifiable.
3. **Audit & Tally Module:** Aggregates verified entries and ensures zero discrepancies between cast ballots and final counts.

## Author
**Muhammad Sharjeel Shahid**  
BS Computer Science | Government College University, Faisalabad  
GitHub: [@sharjeel1234-cloud](https://github.com)
