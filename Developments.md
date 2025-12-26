This section tracks recent updates, feature additions, fixes, and architectural changes across ZCI’s internal software systems. It provides visibility into active development efforts and serves as a lightweight changelog for stakeholders who need to understand what has changed and why.

Links in this section should reference relevant development pages, pull requests, or documentation updates as systems evolve.

# 2025

## TimeBridge

TimeBridge is a Python-based secure desktop application developed for ZCI to automate payroll timecard processing. Its purpose is to eliminate manual Procore exports, enforce consistent payroll formatting, reduce payroll processing time, and minimize human error in payroll workflows.

The application integrates directly with Procore using OAuth authentication and produces payroll-ready outputs in standardized formats suitable for downstream payroll systems and internal review.

### Functional Overview
TimeBridge is designed to automate and standardize the payroll timecard workflow at ZCI, replacing manual exports and ad-hoc formatting with a repeatable, auditable process. The application serves as an intermediary between Procore timecard data and payroll ingestion systems, ensuring consistency and reducing operational overhead.

From a user perspective, the workflow begins with secure authentication, followed by authorization against Procore via OAuth. Authorized users can then select project scopes, pay periods, and export configurations to generate payroll-ready outputs. TimeBridge enforces business rules and formatting constraints at export time, ensuring that downstream payroll systems receive data in a consistent and validated structure.

The application supports both direct CSV generation and optional Excel workbook integration, allowing flexibility in how payroll teams review, adjust, or archive timecard data. By automating repetitive steps and embedding validation logic into the export process, TimeBridge significantly reduces processing time while minimizing human error.

### Technical Design
TimeBridge is implemented as a secure desktop application with a modular architecture that separates authentication, data ingestion, transformation, and export concerns. This design allows core functionality to remain stable while enabling targeted enhancements or integration updates over time.

The application integrates with Procore using OAuth-based authentication and consumes timecard data through Procore’s API endpoints. Retrieved data is normalized into internal data structures that represent employees, projects, cost codes, and time entries. These structures are then processed through a transformation layer that applies payroll-specific rules, formatting requirements, and validation checks.

Export logic is encapsulated to support multiple output formats, including standardized CSV files and Excel workbooks. Configuration and environment-specific details are abstracted to simplify deployment and maintenance across systems. Logging and error handling are incorporated throughout the pipeline to aid debugging and ensure traceability of exported payroll data.

## Greg's Forecasting Tool

Greg’s Forecasting Tool is an internal application originally developed to support project budget/cost forecasting and operational planning at ZCI. It provides structured inputs and calculations designed to assist leadership on the field for any project.

This section documents the tool’s purpose, core functionality, and intended usage. Additional technical details, data sources, and assumptions should be recorded here to ensure transparency and continuity as the tool evolves.

**©2025 Zlotnick Construction, Inc. All Rights Reserved.**

