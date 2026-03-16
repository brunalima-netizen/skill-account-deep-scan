---
name: account-deep-scan
description: Deep environment scan for a CloudZero customer — analyzes top cost drivers over 3 months, evaluates CloudZero setup quality (dimensions, telemetry, tags), surfaces optimization opportunities, flags anomalies, and generates a PDF report saved to the client's folder
---

# Account Deep Scan Skill

## Overview

This skill performs a comprehensive CloudZero environment analysis for a specific customer. It goes beyond weekly trend monitoring to evaluate both the cost data and the quality of the CloudZero setup itself, then generates a PDF report with findings and recommendations.

## How to Invoke

```
/account-deep-scan

Run deep scan for [Client Name]
```

## What It Does

### 1. Cost Analysis (Last 3 Months)
- Pull monthly cost data grouped by Cloud Provider + Service
- Identify top 10-15 cost drivers
- Flag services with significant MoM growth (>15%)
- Flag services that appeared or disappeared (new costs, zeroed out)
- Calculate estimated monthly run rate

### 2. CloudZero Setup Quality Check
- List all custom dimensions (User:Defined:*)
- List all active telemetry streams
- List available tags (CZ:Tag:*)
- Assess: are tags being used in custom dimensions?
- Flag: underdeveloped setup (fewer than 5 custom dimensions for spend >$50K/mo)
- Flag: no active production telemetry streams
- Identify unused native dimensions (e.g. GenAI dimensions available but not surfaced)

### 3. Optimization Opportunities
- Pull all open Optimize recommendations (status: not_started)
- Group by category and effort level
- Calculate total estimated monthly savings
- Highlight quick wins (low effort, immediate action)

### 4. Anomaly Detection
- Flag services with >30% MoM change
- Flag new Marketplace charges with no prior history
- Flag services that dropped to zero (potential churn signal or optimization done)

### 5. GenAI Opportunity Check
- Check if Bedrock, OpenAI, or other AI services are present
- Check if GenAI native dimensions are available but unused
- Flag as opportunity if AI spend is growing and not being tracked by model/team/feature

## Output Structure

Report saved as PDF to:
```
/Documents/Customers/[Client Name]/environment-scan-[YYYY-MM-DD].pdf
```

Also saved as HTML (source file) in the same folder.

### PDF Sections
1. Executive Summary (spend level, MoM trend, health score)
2. Top Cost Drivers (table with 3-month trend)
3. Immediate Alerts (anomalies, new charges, spikes)
4. CloudZero Setup Assessment (dimensions, telemetry, tags)
5. GenAI Opportunity (if applicable)
6. Optimize Recommendations Summary
7. Recommended Next Steps (top 5, prioritized)

## Requirements

- Must be connected to the correct CloudZero org via MCP before running
- Verify active org with get_org_context before starting
- Use billed_cost as default cost type
- PDF generation via Chrome headless (same method as existing deliverables)

## Output Example

```
Deep scan complete for Infinity Tracking.
- Monthly spend: ~$147K (Feb 2026)
- MoM growth: +39% (Dec 2025 to Feb 2026)
- Setup: underdeveloped (4 custom dimensions)
- Anomalies: Sisense appeared at $33.5K in Feb
- Open savings: ~$165/mo (12 recommendations)
- GenAI: Bedrock growing +33%, native dimensions available but unused
- PDF saved to: /Documents/Customers/Infinity Tracking/environment-scan-2026-03-17.pdf
```
