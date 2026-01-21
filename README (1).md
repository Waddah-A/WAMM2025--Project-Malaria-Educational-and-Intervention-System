# Malaria Educational and Intervention System

A two-part **grounded AI** system designed to improve healthcare practitioners' knowledge of malaria case management in Sudan.

> All AI responses are anchored exclusively to the **Sudan National Malaria Treatment Protocol 2023** — ensuring accuracy, consistency, and alignment with national guidelines.

## Impact

The system was deployed as an interventional tool in a clinical audit at a Sudanese hospital, where it demonstrated **promising improvement in healthcare workers' knowledge and practices** related to malaria case management.

## Overview

This project combines automated knowledge assessment with a **grounded AI chatbot** to provide accessible, protocol-based guidance for healthcare workers. The system never generates unverified information; every response is retrieved from or validated against the official protocol.

### System A: Knowledge Assessment
- Google Forms-based questionnaire (21 questions covering all 7 protocol chapters)
- Automated scoring and personalised feedback via GPT-4
- Email delivery of results with recommendations and resources

### System B: AI Chatbot
- Multi-channel access (WhatsApp via Ultramsg, web browser)
- Triple-layer grounding system ensuring responses are anchored to the official protocol
- Dynamic quiz generation with spaced repetition
- Expert review workflow for quality assurance

## Technical Stack

- **Backend:** Flask (Python 3.12)
- **AI Model:** Gemini 2.0 Flash (Vertex AI)
- **Grounding:** Vertex AI Search + RAG with local file fallback
- **Database:** SQLite
- **WhatsApp API:** Ultramsg

## Grounding Architecture

The system uses a three-layer approach to ensure accuracy:

1. **Layer 1:** Native Vertex AI grounding (confidence threshold: 60%)
2. **Layer 2:** Explicit search + generation (quality threshold: 70%)
3. **Layer 3:** Local TF-IDF retrieval (guaranteed fallback)

## Cost

Approximately **$11 per user per year** at scale, making it viable for deployment across Sudan's healthcare network.

## Status

🚧 **Repository under construction** — Code files will be uploaded after cleaning and refactoring.

## Acknowledgements

Development was assisted by **Claude Sonnet 4.5** (Anthropic), which supported the coding and architecture design process.

---

*Based on the Sudan National Malaria Case Management Protocol 2023 (FSMOH)*
