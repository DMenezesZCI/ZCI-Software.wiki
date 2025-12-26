# Onboarding Checklist
This checklist is intended to help new developers and operators become productive with ZCI’s internal software systems as efficiently and safely as possible. It applies to both engineering and operational staff interacting with TimeBridge or other internal tools.

## Accounts & Access

- GitHub access to relevant ZCI repositories

- Procore account with appropriate API permissions

- Payroll system read-only access (if applicable)

- Access to internal documentation and credential storage

- VPN or network access (if required)

## Environment Setup

- Install required runtime dependencies (VS code is strongly recommended for developing, using the latest version of Anaconda).

- Clone repositories locally

- Configure environment variables and secrets (see Security & Compliance Notes)

- Verify local build/run of most recent developments

## Documentation Familiarization (for any app made under ZCI)

- Read Application Functional Overview

- Read Application Technical Design

- Review Integrations & Data Flow

- Review Known Limitations & Assumptions

## First Tasks

- Run a local export using test data

- Review a recent pull request

- Fix or improve a small, low-risk issue

## Validation

- Confirm ability to deploy or package the application (if applicable)

- Confirm understanding of escalation paths

- Add yourself to Contact & Escalation Matrix



# CI/CD & Deployment Guide
This section documents how ZCI internal software is built, tested, and deployed. The goal is reproducibility, auditability, and low-risk releases.

# Testing & QA Strategy
This section describes how correctness, stability, and reliability are ensured across ZCI software systems.

# Backups, Recovery & Data Retention
This section defines policies and procedures for protecting payroll data and ensuring recoverability.

# Security & Compliance Notes
This section documents security practices related to ZCI’s internal software.