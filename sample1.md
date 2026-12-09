# Enterprise Product Knowledge Chatbot: On-Site Assessment Playbook

A step-by-step plan for building the Enterprise Product Knowledge Chatbot within a typical 90-to-120-minute on-site build window. Time is split into four strict phases, each mapped to the assessment requirements.

## Time Budget

| Phase | Window | Goal |
|-------|--------|------|
| 1. Clarify & Lock Contracts | 0-10 min | Confirm rules, fix payload shapes, scaffold folders |
| 2. Thin Vertical Slice | 10-35 min | End-to-end streaming chat with one model |
| 3. Core Requirements | 35-80 min | RAG, multi-model router, telemetry |
| 4. Edge-Case Testing & Defense Prep | Final 10-15 min | Verify, harden, write README |

---

## Phase 1: Clarify & Lock Contracts (First 10 Minutes)

### Confirm environment rules immediately
- Are external LLM API keys provided, or should you stub/mock an adapter fallback?
- Are documentation lookups permitted?

### Define shared types/contracts first
Before writing any UI or RAG logic, lock down the exact payload shapes from the prompt.

**Request:** `POST /chat`

```json
{
  "model": "string",
  "messages": [{ "role": "user | assistant", "content": "string" }],
  "systemPrompt": "string",
  "knowledgeBaseId": "string"
}
```

**Response / stream metadata:**

```json
{
  "inputTokens": 0,
  "outputTokens": 0,
  "cost": 0,
  "model": "string",
  "latencyMs": 0,
  "sourceChunks": []
}
```

### Scaffold clean folder boundaries
Separate the backend into distinct modules so the code is immediately readable during the 1-hour defense:

```
backend/
├── routes/chat
├── services/ragRetriever
├── services/llmRouter
└── data/knowledgeBase
```

---

## Phase 2: Ship a "Thin Vertical Slice" (Minutes 10-35)

### Connect UI to backend end-to-end with one model first
- Build a clean React chat layout: message list, input box, and a "New Conversation" reset button.
- Wire it to `POST /chat` using Server-Sent Events (SSE, `text/event-stream`) with a single working LLM provider.

### Verify streaming early
- Confirm tokens render incrementally in the browser.
- Confirm `messages[]` persists multi-turn context in state.

Once this works, you already have a passing end-to-end application, even if time runs short later.

---

## Phase 3: Layer Core Requirements in Priority Order (Minutes 35-80)

### 1. Mock Knowledge Base & Grounded RAG (~15 min)

**Knowledge base**
- Create a clean JSON or Markdown knowledge base covering 3 distinct TechCorp products.
- Include everything the sample queries need, so every one works live:
  - Pricing tiers
  - Salesforce integration versions
  - v4.2 Analytics release notes
  - API 403 troubleshooting
  - SAML 2.0 SSO
  - Priority 1 SLA

**Chunking and retrieval**
- Split documents by logical headings/sections, preserving pricing tables and troubleshooting steps intact.
- Implement a lightweight, deterministic retriever: TF-IDF / BM25, or keyword-overlap scoring with a minimum relevance threshold.

**Grounding**
- Inject the top-*k* chunks into the system prompt with a strict rule:

  > Answer ONLY using the provided context. If the answer is not present, explicitly state that you do not have that information in the product documentation.

- Return the matched `sourceChunks` so the UI can display citations.

### 2. Multi-Model Router & Automatic Fallback (~15 min)

- Wrap Claude, OpenAI, and Gemini behind a single `LLMProvider` interface: `streamChat(messages, systemPrompt)`.
- Normalize role formats (`user` / `assistant`) so switching the UI dropdown mid-conversation preserves full history seamlessly.
- Include provider name and a short description in the dropdown metadata.
- Wrap provider calls in a failover helper that automatically retries with a secondary provider if the primary throws a **429**, a **5xx**, or a **timeout**.

### 3. Token, Cost & Context-Window Telemetry (~15 min)

- Calculate input/output tokens, using provider usage metadata from the final SSE event or a character/word estimator fallback.
- Multiply by a per-model rate table to display per-message and running session totals.
- Add a context-window progress indicator:
  - Amber at **75%** of the selected model's context window
  - Red at **90%**
- Add a client-side "Export Usage (CSV / JSON)" button using `Blob` + `URL.createObjectURL`.

---

## Phase 4: Edge-Case Testing & Defense Prep (Final 10-15 Minutes)

### Run the prompt's exact sample queries
- Test 2-3 questions from the sheet.
- Add one out-of-scope question (e.g., "What is TechCorp's vacation policy?") to prove the hallucination guardrail works live.

### Verify error handling
- Simulate an invalid key or a forced primary-model failure.
- Demonstrate graceful error handling and automatic fallback.

### Leave a concise project README
It becomes your cheat sheet for the 1-hour review. Include:
- An ASCII architecture diagram
- Key design decisions
- 3-4 bullet points on what you would upgrade for production:
  - Vector DB
  - Redis session store
  - SSO/RBAC
  - Server-locked system prompts

---

## Checklist

- [ ] Environment rules confirmed (API keys vs. mock adapter, docs lookups)
- [ ] Request/response contracts locked
- [ ] Backend folder boundaries scaffolded
- [ ] React chat UI streaming over SSE with one provider
- [ ] Multi-turn context persists; "New Conversation" resets it
- [ ] Mock KB covers 3 products and all sample-query topics
- [ ] Retriever returns top-*k* chunks with relevance threshold
- [ ] Grounding prompt enforced; citations shown in UI
- [ ] Claude / OpenAI / Gemini behind `LLMProvider`; mid-conversation switching works
- [ ] Failover on 429 / 5xx / timeout
- [ ] Token, cost, and running-total display
- [ ] Context-window indicator (amber 75%, red 90%)
- [ ] CSV / JSON usage export
- [ ] Sample queries + out-of-scope query tested
- [ ] Forced-failure fallback demonstrated
- [ ] Final README with ASCII diagram, design decisions, production upgrades
