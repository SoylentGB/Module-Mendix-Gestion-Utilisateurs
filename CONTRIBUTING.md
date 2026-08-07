# CONTRIBUTING.md

# Contributing Guide

Thank you for contributing to the **Mendix User & Access Management Module**.

This document describes the development standards, branching strategy, coding conventions, review process, and best practices to ensure consistency, maintainability, and quality across the project.

---

# Project Objective

This module provides:

- User lifecycle management
- Access request management
- Role assignment management
- Approval workflows
- Audit and compliance capabilities
- Integration with IAM and HR systems

The project targets **Mendix 10.8** and follows Mendix development best practices.

---

# Development Principles

All contributions must follow these principles:

- Security First
- Workflow Driven
- API First
- Auditability
- Reusability
- Low-Code Best Practices
- Minimize Custom Code
- Separation of Concerns

---

# Getting Started

## Prerequisites

Required software:

- Mendix Studio Pro 10.8
- Git
- GitHub Account
- Access to the repository
- Access to development environment

Recommended:

- Postman
- Visual Studio Code
- Azure DevOps
- Entra ID Test Environment

---

# Branching Strategy

GitFlow workflow is recommended.

## Main Branches

| Branch | Purpose |
|----------|----------|
| main | Production releases |
| develop | Integration branch |
| release/* | Release preparation |
| hotfix/* | Production fixes |

---

## Feature Branches

Use the following convention:

```text
feature/<issue-number>-short-description
