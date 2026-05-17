# SpecTrack — MES-Inspired Laboratory Sample Management System

## Overview

SpecTrack is a full-stack Laboratory Sample Management System inspired by real-world MES (Manufacturing Execution System) and LIMS (Laboratory Information Management System) workflows used in life sciences, pharmaceutical, and testing laboratories.

The system manages the complete lifecycle of laboratory samples from registration to testing, QA review, approval, rejection handling, audit logging, and analytics.

This project focuses on workflow automation, process traceability, configurable testing parameters, and quality assurance operations.

---

# Key Features

## Sample Lifecycle Management

* Sample registration and tracking
* Unique sample ID generation
* Barcode/QR support
* Sample status monitoring
* Priority-based sample handling

## Role-Based Access Control (RBAC)

Different system access levels for:

* Admin
* Lab Manager
* Analyst
* QA Reviewer

## Analyst Workflow

* Sample assignment
* Test execution
* Result entry
* Resubmission after rejection

## QA Review Workflow

* Review test results
* Approve/reject reports
* Add rejection remarks
* Rework cycle handling

## Configurable Test Parameters

Admin can dynamically configure:

* Test name
* Minimum/Maximum acceptable range
* Units
* Sample-type-specific validations

## Automated OOS Detection

The system automatically detects Out-Of-Specification (OOS) values by comparing test results with configured acceptable ranges.

Example:

* Allowed pH Range: 6.5–7.0
* Entered Value: 7.4
* System Status: OOS Flagged

## Audit Logging

Tracks all important activities:

* Result updates
* QA actions
* User activities
* Status transitions

## Dashboard & Analytics

* Pending samples
* Approved/rejected statistics
* Analyst workload tracking
* Turnaround time monitoring
* OOS trend analysis

## Real-Time Notifications

* Sample assignment alerts
* QA rejection notifications
* OOS warnings
* Workflow updates

---

# Project Objectives

* Automate laboratory workflows
* Improve traceability and accountability
* Reduce manual validation effort
* Simulate enterprise-level MES/LIMS operations
* Demonstrate workflow automation and analytical problem-solving

---

# System Workflow

```text
Sample Received
       ↓
Sample Registered
       ↓
Assigned to Analyst
       ↓
Testing Performed
       ↓
Results Submitted
       ↓
Automatic Validation & OOS Detection
       ↓
QA Review
   ↓         ↓
Approved   Rejected
   ↓          ↓
Report      Back to Analyst
Generated
```

---

# Tech Stack

## Frontend

* React.js
* Tailwind CSS / Material UI
* Redux Toolkit
* Axios

## Backend

* Node.js
* Express.js

## Database

* MongoDB
* Mongoose

## Authentication

* JWT Authentication
* Role-Based Authorization

## Real-Time Communication

* Socket.IO

## Optional AI/ML Integration

* Python
* FastAPI
* Scikit-learn

---

# Planned Modules

## Authentication Module

* Login/Signup
* JWT Authentication
* Role-based routing

## Sample Management Module

* Sample registration
* Status updates
* Sample tracking

## Test Management Module

* Dynamic test creation
* Range configuration
* Validation rules

## QA Module

* Approval/rejection workflow
* Remarks system
* Rework cycle

## Notification Module

* Real-time alerts
* Workflow notifications

## Reporting Module

* PDF report generation
* Sample summary export

## Analytics Module

* Dashboard charts
* OOS analysis
* Productivity tracking

---

# Database Collections

## Users

Stores user information and roles.

## Samples

Stores sample metadata and lifecycle status.

## Test Parameters

Stores configurable test ranges and validation rules.

## Test Results

Stores analyst-entered testing results.

## Audit Logs

Stores all workflow activities and changes.

---

# Future Enhancements

* AI-based anomaly detection
* Instrument integration simulation
* Electronic signatures
* Advanced analytics dashboard
* SLA tracking
* CAPA (Corrective and Preventive Action) module
* Multi-laboratory support
* Cloud deployment

---

# Learning Outcomes

This project demonstrates:

* Workflow automation
* Enterprise application architecture
* Business process mapping
* Role-based systems
* REST API development
* Real-time systems
* QA validation workflows
* Audit traceability
* Analytical and logical problem-solving

---

# Installation (Planned)

```bash
# Clone repository
git clone https://github.com/your-username/spectrack-mes.git

# Install frontend dependencies
cd frontend
npm install

# Install backend dependencies
cd backend
npm install

# Run frontend
npm run dev

# Run backend
npm start
```

---

# Project Status

🚧 Currently Under Development

Core workflow architecture, database schema planning, and system design are completed. Feature implementation is actively in progress.

---

# Author

Sneha Dodiya

B.E. Computer Engineering Student
L.D. College of Engineering
