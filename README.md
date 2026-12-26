# Smart Farming Advisory and Crop Management Agent
Problem Statement 11 | Domain: Agriculture & AgriTech

An agent design that helps farmers choose crops, plan irrigation and fertiliser, respond to weather and track farm activities.

## Features
1. Crop recommendation
2. Weather-based farming assistance
3. Crop management advisory
4. Agricultural knowledge retrieval (RAG)
5. Farm management dashboard

## Tech stack
IBM watsonx Orchestrate, IBM Cloud, IBM Granite (`ibm/granite-4-h-small`)

## Repository structure
- `ibm-agent/` agent description, instructions, tools and architecture
- `knowledge-base/` reference documents for RAG
- `screenshots/` output screenshots
- `yourproblemstatement.pdf`
- `projectpresntation.pptx`

## Setup
1. In watsonx Orchestrate, create an agent named `Smart_Farming_Advisor`.
2. Select the Granite model.
3. Paste the description and instructions from `ibm-agent/`.
4. Upload agricultural documents as the knowledge base.
5. Add the tools listed in `ibm-agent/tools-and-integrations.md`.

## Test prompt
"I have 2 acres of black soil near Nagpur. What should I sow this season, and should I irrigate this week?"
