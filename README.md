# Multi-Agent AI Contract Review System (Temporal + Python)

This project is a hands-on implementation of an AI-powered contract review system using **Temporal.io** and **Python**. It focuses on building a reliable workflow that handles parallel processing, human-in-the-loop actions, and dynamic updates.

---

## System Flow
`Client (FastAPI) → Temporal Server → ContractReviewWorkflow → [PDFSummaryWorkflow × N] → LLM → Human Review → Final Report`

---

## What I Built & Tested
- **Parallel Document Processing**: Uses dynamic child workflows to process multiple contract PDFs stored on S3 at the same time.
- **Human-in-the-Loop (HITL)**: Workflow pauses safely using Temporal timers, waiting for human decisions (Assign, Revise, Approve) without keeping resources busy.
- **Dynamic Updates**: Sends feedback during execution (like requesting an Arabic translation) to update the generated report on the fly.
- **Reliable Execution**: Full state management and auto-retries handled natively by Temporal.

---

## Tech Stack & Prerequisites

**Prerequisites:**
- Docker Desktop (Running)
- Python 3.11+
- AWS S3 bucket credentials & LLM API Key

**Tech Stack:**
- **Orchestration**: Temporal.io (Running locally via Docker Desktop)
- **Language**: Python 3.11
- **API Framework**: FastAPI
- **AI/LLM**: Custom LLM integration for report generation

---

## How to Run Locally

1. **Start Temporal Server**:
   Ensure Docker Desktop is running, then start Temporal:
   cd setup/samples-server/compose
   docker compose -f docker-compose-postgres.yml up -d

2. **Set Up Environment Variables**:
   Copy `.env.example` to `.env` in each app folder and fill in your API keys & S3 settings.

3. **Start the Worker**:
   cd apps/ai-contract-review
   python worker.py

4. **Start the Client API**:
   cd client-app
   uvicorn main:app --reload --port 5000

---

## Example Requests

1. **Start Workflow**:
   curl -X POST http://localhost:5000/contract-review/start \
     -H "Content-Type: application/json" \
     -d '{
         "s3_paths": [
           "s3://temporal-dev/legal-docs/vendor-service-agreement.pdf",
           "s3://temporal-dev/legal-docs/nda-innovate-consultpro.pdf",
           "s3://temporal-dev/legal-docs/software-license-globalsoft.pdf"
         ]
     }'
   *(Copy the `workflow_id` returned in the JSON response to use in the following commands)*

2. **Assign Reviewer**:
   curl -X POST http://localhost:5000/contract-review/<WORKFLOW_ID>/assign \
     -H "Content-Type: application/json" \
     -d '{"name": "Mohamed"}'

3. **Request Revision (Translate to Arabic)**:
   curl -X POST http://localhost:5000/contract-review/<WORKFLOW_ID>/revise \
     -H "Content-Type: application/json" \
     -d '{"feedback": "Please write the report in Arabic."}'

4. **Approve Workflow**:
   curl http://localhost:5000/contract-review/<WORKFLOW_ID>/approve