# SunBridge Asset Atrium Manager — Platform Documentation

> **Disclaimer: This is not official product documentation.** This is an independent portfolio sample about investment management platforms. SunBridge, FGS and Asset Atrium are fictional names, and the architecture, configuration and data shown are examples. Other companies’ products are named only as examples of common technology. It is not connected to, approved by or endorsed by any company.

Enterprise HTML documentation for the SunBridge Asset Atrium Manager (FGS Asset Atrium) investment management platform. Topics include system architecture, batch processing (NAV calculation), high availability, multi-time zone fund processing, failover design, and release governance.

## Overview

Asset Atrium Manager is an enterprise investment management platform by SunBridge (now FGS). It serves asset managers, hedge funds, insurance companies, pension funds, and fund administrators globally. This documentation covers platform architecture, operational procedures, and release impact governance.

Static HTML site hosted via GitHub Pages. No build tools or backend required.

## Pages

| Page | Topic |
|------|-------|
| `index.html` | Platform documentation overview |
| `platform-overview.html` | Asset Atrium modules — ATIM, Settlement Manager, Fund Administrator |
| `system-architecture.html` | J2EE architecture — WebLogic, Oracle RAC, MQ, SWIFT, Bloomberg |
| `high-availability-enhancement.html` | HA design — clustering, Oracle RAC, DR, rolling restarts |
| `batch-processing-framework.html` | NAV calculation batch orchestration and scheduling |
| `multi-time-zone-processing.html` | Global fund processing zones, calendars, NAV cut-offs |
| `failover-and-audit-design.html` | JMS failover, JTA transactions, Oracle audit trail |
| `database-and-configuration-updates.html` | Oracle schema management, Liquibase, reference data |
| `release-impact-summary.html` | Release governance — CAB, ops readiness, risk assessment |
| `diagrams/index.html` | Mermaid diagram library |
| `repodocs-ai/index.html` | RepoDocs AI — product overview, vision, target market, goals |
| `repodocs-ai/architecture.html` | RepoDocs AI — tech stack and five-subsystem architecture |
| `repodocs-ai/template-library.html` | RepoDocs AI — documentation template library and metadata schema |
| `repodocs-ai/prompt-framework.html` | RepoDocs AI — AI prompt framework and diagram templates |
| `repodocs-ai/validation-system.html` | RepoDocs AI — validation system and repository structure |

## Technology

- HTML (~94%)
- CSS (~4%)
- JavaScript (~2% — navigation and Mermaid diagrams)
- No frameworks, no build pipeline

## Usage

Open `index.html` in any browser, or deploy to GitHub Pages for hosted access.

## Dark / Light Mode

All pages support dark and light themes via a toggle button in the navigation bar. The selected theme persists in `localStorage`. System preference (`prefers-color-scheme`) is respected on first visit.

## Status

**Phase: Operations & Maintenance — Complete**

| Area | Status |
|------|--------|
| Platform architecture docs | Complete |
| Batch processing framework | Complete |
| High availability & failover design | Complete |
| Multi-time zone processing | Complete |
| Database & configuration management | Complete |
| Release governance framework | Complete |
| Dark / light theme support | Complete |
| RepoDocs AI documentation | Complete |

## Future Enhancements

- Fund Administrator module deep-dive (accounting, NAV publishing, distribution)
- Settlement Manager end-to-end trade lifecycle walkthrough
- Bloomberg BVAL / Refinitiv integration configuration guide
- SWIFT Alliance Lite2 connectivity procedures

---

*SunBridge Asset Atrium Manager (FGS) — Portfolio demonstration project. Not affiliated with any organization.*
