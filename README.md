# OpenClaw VC Research Assistant

A cloud-hosted, multi-agent AI assistant designed to support venture capital research, company intelligence and automated investment reporting.

Built using OpenClaw and deployed on AWS EC2.

## Project Overview

The project explores how AI agents can support recurring research workflows for venture capital professionals, from company and industry research to earnings analysis and automated report delivery.

## Architecture

- **OpenClaw:** Agent orchestration and execution framework.
- **AWS EC2:** Cloud-hosted deployment.
- **Main agent:** General-purpose personal assistant.
- **VC research agent:** Dedicated research workspace and investment-analysis workflows.
- **Gmail integration:** Automated delivery of research reports.
- **Gog CLI:** Google Workspace integration and email operations.

## Key Workflows

### 1. Quarterly Earnings Research

A structured monitoring and reporting workflow for publicly listed companies.

The HUL implementation covers:

- Monitoring official investor-relations announcements.
- Tracking earnings and board-meeting dates.
- Retrieving results releases, presentations, financial workbooks and call transcripts.
- Analysing financial and segment performance.
- Extracting management commentary and analyst Q&A.
- Producing structured investment research reports.
- Delivering reports through email.
- Preventing duplicate reports and managing adaptive monitoring schedules.

See [HUL Quarterly Results Monitor](workflows/hul-quarterly-results-monitor.md).

### 2. Investment Research Reporting

A sample investment research report on Hindustan Unilever Limited's September 2026 quarter.

The report includes:

- Investment view
- Financial performance
- Segment performance
- Management commentary and risks
- Analyst Q&A
- Financial and segment comparisons
- Source references and retrieval limitations

See [Sample Research Report](sample-reports/hul-sept-quarter-2026-report-email.md).

An HTML version is also included.

## Technology

- OpenClaw
- AWS EC2
- Ubuntu
- Node.js
- Google Workspace / Gmail
- Gog CLI
- AI agent workflows

## Project Status

The cloud deployment, multi-agent configuration and Gmail report-delivery integration have been established. The HUL research workflow and sample report demonstrate the research and reporting approach.

The repository contains selected project documentation and sample deliverables. It does not contain live credentials, private agent configuration or deployment secrets.

## Purpose

This project is an exploration of practical AI-agent applications in venture capital: reducing repetitive research work, structuring investment intelligence and automating the delivery of useful analysis.
