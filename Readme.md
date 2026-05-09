# Verilyx AI Voice Agent System

An advanced AI-powered outbound voice automation workflow built with n8n.

This system automatically:

* Receives lead form submissions
* Enriches and researches businesses
* Generates AI-powered multilingual call scripts
* Creates realistic voice responses with ElevenLabs
* Makes outbound calls using Twilio
* Holds contextual AI conversations
* Books appointments via Cal.com
* Generates custom AI solution proposals
* Sends summaries via Email, SMS/WhatsApp, Telegram, and Slack
* Stores all interactions in Airtable

---

# Workflow
![AI Voice Agent Workflow](voice-agent.png)

---

# Features

## AI Lead Qualification

* Accepts inbound form submissions through webhook
* Validates and normalizes lead data

Supported fields:

* Name
* Email
* Phone
* Website
* Language
* Business Type

---

## Business Intelligence & Enrichment

Automatically enriches leads using:

* Apollo.io
* Hunter.io
* Tavily AI Search
* Firecrawl

Capabilities:

* Website crawling & scraping
* Company research
* Email verification
* Contact enrichment
* Context generation for AI conversations

---

# Voice AI Stack

## Text-to-Speech

Powered by:

* ElevenLabs

Features:

* Multilingual voice generation
* Natural voice synthesis
* Dynamic AI-generated audio

---

## Telephony

Powered by:

* Twilio

Features:

* Outbound calls
* Speech gathering
* Call retries
* SMS fallback
* WhatsApp support
* Call recordings
* TwiML generation

---

# AI Conversation Engine

Built using:

* OpenAI GPT-4o
* n8n LangChain nodes

Capabilities:

* Context-aware conversations
* Memory-based interactions
* Dynamic response generation
* Multi-turn AI voice conversations
* Tool calling
* Appointment booking
* Solution generation

---

# Supported Languages

The workflow supports multilingual conversations including:

* English
* Arabic
* French
* Spanish
* German

Additional languages can be added easily.

---

# Workflow Architecture

## 1. Form Submission

User submits a form → webhook receives data.

---

## 2. Lead Validation

The workflow:

* Cleans phone numbers
* Validates emails
* Generates session IDs
* Detects website availability

---

## 3. Business Research

If a website exists:

* Website is crawled
* Company data is enriched
* AI builds business context

If no website exists:

* AI uses smart discovery questions during the call

---

## 4. AI Script Generation

GPT-4o dynamically generates:

* Personalized opening messages
* Discovery questions
* Conversation guidance
* Listening keywords

---

## 5. Voice Generation

ElevenLabs converts AI-generated text into realistic voice audio.

Audio is uploaded to S3-compatible object storage.

---

## 6. Outbound Call

Twilio initiates the call and streams conversational turns through webhook-based AI interaction.

---

## 7. Conversational AI

The AI agent:

* Understands speech input
* Maintains memory
* Uses tools
* Searches the web
* Books appointments
* Generates business solutions

---

## 8. Post-Call Analysis

After the call:

* GPT-4o analyzes transcript
* Extracts sentiment
* Detects intent
* Generates summaries
* Creates action items

---

## 9. Follow-Up Automation

Automatically sends:

* Email summaries
* SMS / WhatsApp updates
* Telegram notifications
* Slack alerts

---

# Tech Stack

| Category        | Technology             |
| --------------- | ---------------------- |
| Workflow Engine | n8n                    |
| LLM             | OpenAI GPT-4o          |
| Voice AI        | ElevenLabs             |
| Telephony       | Twilio                 |
| Scheduling      | Cal.com                |
| Database        | Airtable               |
| Web Search      | Tavily                 |
| Web Crawling    | Firecrawl              |
| Storage         | AWS S3                 |
| Notifications   | Gmail, Telegram, Slack |

---

# Webhooks

## Form Submission

POST /webhook/voice-agent-form-submit

### Example Payload

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "+14155550123",
  "website": "https://example.com",
  "language": "en",
  "business_type": "real estate"
}
```

---

## Call Status Webhook

POST /webhook/call-status

Used by Twilio to report:

* completed
* busy
* no-answer
* failed

---

## Conversational Turn Webhook

POST /webhook/voice-agent-turn

Handles each speech interaction turn.

---

## Recording Complete Webhook

POST /webhook/recording-complete

Processes completed recordings and AI post-call analysis.

---

# AI Agent Tools

## Web Search Tool

Allows the AI agent to search the internet in real time.

---

## Appointment Booking Tool

Books meetings using Cal.com.

---

## Solution Generator Tool

Generates custom AI automation recommendations and proposals dynamically.

---

# Airtable Schema

Recommended fields:

| Field            | Type      |
| ---------------- | --------- |
| session_id       | Text      |
| name             | Text      |
| phone            | Text      |
| email            | Text      |
| website          | URL       |
| language         | Text      |
| business_type    | Text      |
| company          | Text      |
| title            | Text      |
| email_verified   | Checkbox  |
| call_sid         | Text      |
| call_status      | Text      |
| business_context | Long Text |
| agent_questions  | Long Text |
| listen_for       | Long Text |
| summary          | Long Text |
| intent           | Text      |
| sentiment        | Text      |
| actions          | Long Text |
| recording_url    | URL       |


---

# Setup Instructions

## 1. Install n8n

```bash
npm install -g n8n
```

Or use Docker:

```bash
docker run -it --rm \
  -p 5678:5678 \
  n8nio/n8n
```

---

## 2. Import Workflow

* Open n8n
* Import the JSON workflow
* Configure credentials
* Activate the workflow

---

## 3. Configure Twilio

Set Twilio webhooks:

* Call status webhook
* Recording callback webhook
* Conversational turn webhook

---

## 4. Configure S3 Storage

Create bucket:

```bash
verilyx-voice
```

Enable:

* Public read access (optional)
* CORS configuration
* Audio uploads

---

# Example Use Cases

* AI Sales Agent
* AI Appointment Setter
* AI Customer Support
* AI Lead Qualification
* AI Real Estate Assistant
* AI SaaS Demo Qualification
* AI Healthcare Intake Agent
* AI Insurance Qualification Calls
* AI Recruitment Screening
* AI Agency Automation

---

# Advanced Features

## Conversation Memory

Maintains multi-turn conversational context.

---

## Smart Retry Logic

Automatically retries no-answer calls after 30 minutes.

---

## Intelligent Routing

Routes calls based on:

* intent
* sentiment
* booking requests
* solution requests

---

## Post-Call Intelligence

Automatically:

* summarizes conversations
* extracts action items
* classifies sentiment
* generates follow-up recommendations

---

# Security Recommendations

Before production deployment:

* Move all API keys to environment variables
* Enable webhook authentication
* Add rate limiting
* Validate Twilio signatures
* Encrypt recordings
* Use signed S3 URLs
* Implement GDPR compliance
* Add monitoring and alerting

---

# Production Recommendations

| Service       | Recommendation               |
| ------------- | ---------------------------- |
| Hosting       | Hetzner / AWS / DigitalOcean |
| Reverse Proxy | Nginx                        |
| SSL           | Cloudflare                   |
| Queue         | Redis                        |
| Database      | PostgreSQL                   |
| Monitoring    | Grafana                      |
| Logs          | Loki                         |
| Scaling       | Docker Swarm / Kubernetes    |

---

# Future Improvements

* Real-time voice streaming
* Vector database memory
* CRM integrations
* Live sentiment detection
* Voice cloning
* RAG knowledge base
* Multi-agent orchestration
* Human handoff system
* Analytics dashboard
* AI scoring engine

---

# Demo Flow

```text
Form Submission
      ↓
Lead Validation
      ↓
Website Crawling + Enrichment
      ↓
AI Script Generation
      ↓
Voice Generation
      ↓
Outbound Call
      ↓
Conversational AI
      ↓
Appointment Booking / Solution Generation
      ↓
Post-Call Analysis
      ↓
Notifications + CRM Update
```

---

# License

MIT License

---

# Credits

Built with:

* n8n
* OpenAI
* ElevenLabs
* Twilio
* Airtable
* Cal.com
* Tavily
* Firecrawl

---

# Author

Kevork Lepedjian
AI Automation Engineer / React & AI Developer
