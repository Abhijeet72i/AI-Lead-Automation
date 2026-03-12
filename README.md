# AI Lead Qualification & Outreach System (n8n)

## Overview
This project builds a Multi-Agent AI automation system using n8n. 
The system processes leads, enriches company data, qualifies leads, 
generates outreach content, and reviews the final message.

## Tech Stack
- n8n (workflow orchestration)
- JavaScript Code nodes
- JSON-based agent communication

## Agents

Lead Intake Agent
Receives and cleans lead data.

Research Agent
Adds company details such as industry and company size.

Qualification Agent
Classifies leads as Hot, Warm, or Cold.

Content Agent
Generates outreach email and LinkedIn message.

Supervisor Agent
Reviews and approves the outreach content.

## Workflow
Trigger → Lead Intake → Research → Qualification → Content → Supervisor

## Output
Qualified lead with generated outreach message ready for sending.