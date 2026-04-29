---
name: genpark-campaign-autopilot
description: An autonomous agent skill that continuously monitors campaign performance, scales winning ad campaigns, and reverts based on custom guardrails.
---

# GenPark Campaign Autopilot Skill

## Overview
This skill allows GenPark agents to act as an autonomous campaign manager, mirroring the capabilities of GrowthGPT's "Autopilot". It continuously evaluates active campaigns across platforms (Meta, Google, TikTok), applying deterministic guardrails and logic to either scale budgets for winning campaigns or pause/revert campaigns that exceed target CPA.

## Capabilities
- **Real-Time Monitoring**: Fetches campaign data on a recurring cadence (e.g., last 72h window) to evaluate signals against targets.
- **Autonomous Scaling**: Adjusts daily budgets dynamically (e.g., +20%) when ROAS and CPA signals are green and frequency is safe.
- **Safety Guardrails & Revert Triggers**: Monitors performance post-scale. If CPA/CPP exceeds targets or CTR drops > 15%, the agent autonomously reverts the budget to the previous safe baseline.
- **Explainable Actions**: Generates an auditable "Reasoning" report for every action (Context -> Reasoning -> Action -> Next Check).

## Usage Instructions
1. Provide the agent with connection credentials to the relevant ad platform APIs (Meta Ads, Google Ads).
2. Define the exact targets (`target_cpa`, `target_roas`) and safety limits (`max_daily_budget`, `revert_trigger_cpa`).
3. Set the evaluation frequency (e.g., every 6 hours).
