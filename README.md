# PaiBox – Engineering Strategy & Innovation Roadmap
### Date: June 2026

---

## Table of Contents

1. [Understanding PaiBox Today](#1-understanding-paibox-today)
2. [Technical Architecture Overview](#2-technical-architecture-overview)
3. [90-Day Execution Plan](#3-90-day-execution-plan)
4. [AI Agent System Design](#4-ai-agent-system-design)
5. [Innovative Feature Proposals](#5-innovative-feature-proposals)
6. [Full-Stack Engineering Approach](#6-full-stack-engineering-approach)
7. [Performance & Scalability Strategy](#7-performance--scalability-strategy)
8. [Developer Workflow & Delivery Cadence](#8-developer-workflow--delivery-cadence)
9. [Risk Management](#9-risk-management)
10. [Why This Approach Wins](#10-why-this-approach-wins)

---

## 1. Understanding PaiBox Today

PaiBox is at an exciting inflection point: **real customers, live work orders, and active feedback loops** already in place. The core challenge isn't product-market fit validation — it's **velocity of feature delivery** while maintaining production quality.

The platform sits at the intersection of:
- **Operational software** (work order management, vendor coordination)
- **Communication infrastructure** (Twilio SMS, push, email)
- **AI automation** (Claude via AWS Bedrock, Lambda agents)

This means engineering decisions must balance **real-time reliability**, **multi-party communication**, and **intelligent automation** simultaneously.

---

## 2. Technical Architecture Overview

### Current Stack Mapping

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                              │
│   React Native (Expo 53) + TypeScript + NativeWind + Zustand    │
│   iOS  │  Android  │  Web  (Single Codebase via Expo Router)    │
└─────────────────────────────────────────────────────────────────┘
                              │
                    WebSocket / STOMP
                              │
┌─────────────────────────────────────────────────────────────────┐
│                       API LAYER                                  │
│              Java 17 + Spring Boot 3 REST API                   │
│              Redis (Cache + Pub/Sub) + PostgreSQL               │
│              Flyway (Schema Migrations)                          │
└─────────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          │                   │                   │
┌─────────────────┐  ┌────────────────┐  ┌───────────────────┐
│  AI LAYER       │  │  COMMS LAYER   │  │  STORAGE LAYER    │
│  AWS Bedrock    │  │  Twilio SMS    │  │  AWS S3           │
│  (Claude)       │  │  SendGrid      │  │  AWS Textract     │
│  Python Lambda  │  │  Push Notifs   │  │  PostgreSQL       │
└─────────────────┘  └────────────────┘  └───────────────────┘
```

### Key Integration Touchpoints

| System | Role | Opportunity |
|--------|------|-------------|
| AWS Bedrock (Claude) | Maintenance diagnostics, triage | Multi-step agent workflows |
| Twilio Conversations | Vendor/tenant SMS threads | AI-assisted response drafting |
| AWS Textract | Document parsing (invoices, leases) | Auto-populate work order fields |
| WebSocket/STOMP | Real-time status updates | Live work order dashboards |
| Redis | Session cache | AI context window caching |

---

## 3. 90-Day Execution Plan

### Month 1 — Foundations & Quick Wins (Days 1–30)

**Goal:** Understand the codebase deeply, ship visible user value fast, build trust.

#### Week 1: Onboarding Sprint
- [ ] Full local environment setup (Docker, Spring Boot, Expo dev build)
- [ ] Trace a complete work order lifecycle: creation → assignment → completion
- [ ] Map all Twilio/SendGrid event hooks and existing Lambda functions
- [ ] Review Flyway migrations to understand schema evolution history
- [ ] Sit in on at least one customer call or review recorded feedback sessions

#### Week 2–3: First Feature Delivery
- [ ] Pick the highest-priority item from the active roadmap
- [ ] Ship a full-stack feature: database migration → API endpoint → React Native UI
- [ ] Write integration tests covering the happy path and key edge cases
- [ ] Deploy to staging and coordinate QA with the team

#### Week 4: Stabilization & Retrospective
- [ ] Address bugs surfaced during week 2–3 feature rollout
- [ ] Document any undocumented patterns discovered (API contracts, state management conventions)
- [ ] Identify technical debt items that could slow future sprints
- [ ] Sync with stakeholders on Month 2 priorities

**Month 1 Deliverable:** ≥2 production-shipped features with test coverage.

---

### Month 2 — AI Agent Acceleration (Days 31–60)

**Goal:** Meaningfully advance the AI automation layer; make the platform smarter.

#### Maintenance Diagnostic Agent Enhancement
- Expand the existing diagnostic agent to handle **multi-turn reasoning** (not just single-pass triage)
- Implement a **confidence scoring system**: high-confidence → auto-route; low-confidence → surface to human
- Build a feedback loop so property managers can correct AI decisions, which feeds a fine-tuning dataset

#### Intelligent Work Order Automation
- Auto-extract structured data from tenant-submitted photos and text using Bedrock + Textract
- Suggest vendor assignment based on issue category, vendor performance history, and geo-proximity
- Generate pre-filled vendor briefing summaries via Claude

#### Twilio AI Co-Pilot
- Draft AI-suggested SMS replies for property managers in Twilio Conversations
- Auto-detect when a tenant message signals urgency (flood, no heat, etc.) and escalate immediately

**Month 2 Deliverable:** At least 2 AI-powered workflows in production; measurable reduction in manual coordination steps.

---

### Month 3 — Scale, Polish & Handoff (Days 61–90)

**Goal:** Harden the platform for growth; leave the codebase in excellent shape.

#### Performance & Reliability
- Profile PostgreSQL queries on the highest-traffic endpoints; add missing indexes
- Implement Redis caching on property/vendor lookup endpoints
- WebSocket connection resilience: reconnect logic, offline queue on mobile

#### Observability
- Structured logging across all Lambda functions (JSON + correlation IDs)
- Alerting for AI agent failures, Twilio webhook errors, and work order SLA breaches
- Dashboard for AI decision accuracy (accepted vs. overridden by humans)

#### Documentation & Knowledge Transfer
- ADRs (Architecture Decision Records) for all major choices made during contract
- Runbook for common operational issues
- Onboarding guide for the next engineer

**Month 3 Deliverable:** Platform measurably more stable, observable, and documented than at contract start.

---

## 4. AI Agent System Design

### Maintenance Diagnostic Agent — Proposed Architecture

```
Tenant Submits Issue
        │
        ▼
┌───────────────────┐
│  Input Processing │  ← Textract (images), Transcription (voice)
│  Normalization    │  ← Structured issue object: { category, severity, description, media }
└───────────────────┘
        │
        ▼
┌───────────────────────────────────────────────┐
│         Claude (AWS Bedrock) — Step 1          │
│  "Classify and triage this maintenance issue"  │
│  Output: { type, urgency, suggestedVendorType, │
│            diagnosticQuestions[], confidence } │
└───────────────────────────────────────────────┘
        │
        ├── High Confidence (>0.85) ──────────────────────────►  Auto-Route to Vendor
        │
        └── Low Confidence (<0.85) ──►  Send Clarifying SMS to Tenant (Twilio)
                                                │
                                                ▼
                                    Tenant Responds
                                                │
                                                ▼
                                ┌───────────────────────────┐
                                │  Claude — Step 2           │
                                │  Re-triage with context    │
                                └───────────────────────────┘
                                                │
                                                ▼
                                   Route or Escalate to PM
```

### Lambda Function Design Pattern

```python
# Proposed handler structure for diagnostic agent
def handler(event, context):
    work_order = parse_event(event)
    
    # Build context-rich prompt
    prompt = build_diagnostic_prompt(
        issue=work_order.description,
        media_analysis=invoke_textract(work_order.attachments),
        property_history=fetch_property_history(work_order.property_id),
        vendor_availability=fetch_available_vendors(work_order.category)
    )
    
    # Invoke Claude via Bedrock
    response = bedrock_client.invoke_model(
        modelId="anthropic.claude-3-5-sonnet-20241022-v2:0",
        body=build_request_body(prompt)
    )
    
    result = parse_claude_response(response)
    
    # Act on result
    if result.confidence >= CONFIDENCE_THRESHOLD:
        auto_assign_vendor(work_order, result.suggested_vendor_type)
        notify_parties(work_order, result)
    else:
        request_tenant_clarification(work_order, result.diagnostic_questions)
    
    # Store result for feedback loop
    store_ai_decision(work_order.id, result)
    
    return result
```

### AI Feedback Loop

```
Human Override Detected
        │
        ▼
Record: { work_order_id, ai_decision, human_decision, override_reason? }
        │
        ▼
Weekly Batch Analysis
        │
        ├── Accuracy metrics by issue category
        ├── Confidence calibration check
        └── Flag systematic misclassifications for prompt revision
```

---

## 5. Innovative Feature Proposals

### 5.1 Predictive Maintenance Intelligence

**Problem:** Property maintenance is almost entirely reactive today.

**Proposal:** Use work order history in PostgreSQL to build a **property health score** per unit. Feed this into a Claude prompt to generate a monthly **Preventive Maintenance Briefing** for property managers.

```
Property: 123 Main St, Unit 4B
Health Score: 67/100 (↓ from 81 last quarter)

⚠️  Recurring Issues Detected:
  - HVAC maintenance: 3 work orders in 8 months (avg. $340/visit)
  - Predicted: Service likely needed again within 60 days
  - Recommended action: Schedule preventive tune-up ($95) → saves est. $245

�  Insight: Units 3B and 4B share HVAC infrastructure. Batching 
    preventive service would reduce total cost by ~30%.
```

**Implementation:** Spring Boot scheduled job → Claude Bedrock → SendGrid email to PM

---

### 5.2 Vendor Performance Intelligence Dashboard

**Problem:** Property managers struggle to evaluate vendor quality objectively.

**Proposal:** Aggregate work order resolution data, response times, cost variances, and tenant satisfaction signals into a **Vendor Scorecard** surfaced in the React Native app.

Metrics per vendor:
- Average response time to assignment
- First-time fix rate (work order not reopened within 30 days)
- Cost vs. estimate variance
- Tenant-reported satisfaction (optional: post-completion SMS survey via Twilio)
- AI-quality assessment of vendor notes/reports

---

### 5.3 Smart Tenant Communication Templates

**Problem:** Property managers send similar messages repeatedly; response quality varies.

**Proposal:** When a PM opens a Twilio Conversations thread, Claude drafts a context-aware suggested reply based on:
- Work order status
- Tenant communication history
- Estimated completion date
- Any known delays or complications

PM can send as-is, edit, or discard. Over time, track which drafts get sent unedited (high quality signal) vs. significantly edited.

---

### 5.4 Document Intelligence Pipeline

**Problem:** Lease clauses about maintenance responsibilities are rarely consulted during work order creation.

**Proposal:** When a work order is created, automatically cross-reference the unit's lease document (stored in S3, parsed by Textract + Claude) to surface relevant clauses:

```
⚡ Lease Alert: Tenant is responsible for HVAC filter replacement 
   per Section 8.2. Confirm responsibility before assigning to vendor?
   [Assign to Vendor]  [Notify Tenant]  [Split Responsibility]
```

---

### 5.5 Real-Time Work Order Status Board (WebSocket)

**Proposal:** A React Native (Web) live operations view for property managers:
- All active work orders as cards with live status updates via STOMP WebSocket
- Color-coded by urgency and SLA proximity
- AI-generated ETA predictions based on vendor response patterns
- One-tap escalation for overdue items

This turns PaiBox's real-time infrastructure into a **control room experience** rather than a list of tickets.

---

## 6. Full-Stack Engineering Approach

### React Native / Expo Principles

```typescript
// State management philosophy: Zustand slices per domain
// No god-store anti-patterns

// workOrderStore.ts
interface WorkOrderStore {
  workOrders: WorkOrder[];
  activeOrder: WorkOrder | null;
  
  // Actions
  fetchWorkOrders: (propertyId: string) => Promise<void>;
  updateOrderStatus: (id: string, status: WorkOrderStatus) => void;
  subscribeToRealtime: (propertyId: string) => () => void; // returns unsubscribe fn
}

// Offline-first approach for mobile
const useWorkOrderStore = create<WorkOrderStore>()(
  persist(
    (set, get) => ({
      // ... implementation
    }),
    { name: 'work-orders', storage: createMMKVStorage() }
  )
);
```

### Spring Boot API Design Conventions

```java
// Proposed: consistent API response wrapper
@RestController
@RequestMapping("/api/v1/work-orders")
public class WorkOrderController {

    // Idempotent status transitions via state machine
    @PatchMapping("/{id}/status")
    public ResponseEntity<WorkOrderResponse> updateStatus(
        @PathVariable String id,
        @Valid @RequestBody StatusUpdateRequest request,
        @AuthenticationPrincipal UserPrincipal principal
    ) {
        // Validate transition is legal (e.g., COMPLETED → OPEN is invalid)
        WorkOrder updated = workOrderService.transitionStatus(id, request, principal);
        
        // Emit WebSocket event for real-time clients
        eventPublisher.publishStatusChange(updated);
        
        return ResponseEntity.ok(WorkOrderResponse.from(updated));
    }
}
```

### Database Migration Strategy

```sql
-- Flyway naming convention: V{version}__{description}.sql
-- Example: V42__add_ai_decision_audit_table.sql

CREATE TABLE ai_decision_audit (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    work_order_id   UUID NOT NULL REFERENCES work_orders(id),
    model_id        VARCHAR(100) NOT NULL,
    prompt_hash     VARCHAR(64) NOT NULL,  -- for reproducibility
    decision        JSONB NOT NULL,
    confidence      NUMERIC(4,3),
    human_override  BOOLEAN DEFAULT FALSE,
    override_reason TEXT,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_ai_decision_work_order ON ai_decision_audit(work_order_id);
CREATE INDEX idx_ai_decision_created ON ai_decision_audit(created_at);
```

---

## 7. Performance & Scalability Strategy

### Caching Architecture

```
Client Request
     │
     ▼
Spring Boot Controller
     │
     ├── Redis Cache HIT ──────────────────► Return cached response (< 5ms)
     │
     └── Redis Cache MISS
              │
              ▼
         PostgreSQL Query
              │
              ▼
         Store in Redis (TTL based on data volatility)
              │
              ▼
         Return response
```

Cache TTL strategy by data type:

| Data Type | TTL | Rationale |
|-----------|-----|-----------|
| Property details | 1 hour | Changes infrequently |
| Vendor profiles | 30 minutes | Updated occasionally |
| Work order list | 30 seconds | Frequently updated |
| Real-time status | No cache | Use WebSocket |
| AI decisions | No cache | Always fresh |

### WebSocket Connection Resilience (Mobile)

```typescript
// Proposed: Expo-compatible WebSocket manager with reconnection
class RealtimeManager {
  private reconnectAttempts = 0;
  private maxReconnectDelay = 30_000; // 30 seconds max backoff
  
  connect(propertyId: string) {
    // Exponential backoff: 1s, 2s, 4s, 8s... capped at 30s
    const delay = Math.min(1000 * 2 ** this.reconnectAttempts, this.maxReconnectDelay);
    
    // Queue updates received while offline
    // Replay when connection restores
  }
}
```

---

## 8. Developer Workflow & Delivery Cadence

### Git Strategy

```
main                 ← Production (protected)
  └── staging        ← Pre-production integration
        └── feat/work-order-ai-triage    ← Feature branches
        └── feat/vendor-scorecard
        └── fix/twilio-webhook-retry
```

### PR Standards

Every PR includes:
- **What:** 1-sentence summary of what changed
- **Why:** Link to ticket or user feedback it addresses
- **How to test:** Step-by-step verification instructions
- **Screenshot/video:** Required for UI changes
- **Migrations:** Flagged explicitly if schema changes are included

### Release Rhythm

```
Monday      Tuesday     Wednesday   Thursday    Friday
───────     ────────    ─────────   ────────    ──────
Planning    Development Development Staging QA  Retro +
+ Sprint    +           +           + Bug fix   Deploy
kickoff     Code review Code review window      to Prod
```

---

## 9. Risk Management

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Bedrock latency spikes affect UX | Medium | High | Async agent invocations; show "analyzing..." state in UI |
| Twilio webhook failures drop messages | Low | Critical | Webhook retry queue + dead-letter logging in PostgreSQL |
| Mobile app WebSocket drops on cellular | High | Medium | Offline queue + reconnect with state reconciliation |
| AI misclassification routes to wrong vendor | Medium | Medium | Confidence threshold gates; human-in-the-loop for edge cases |
| PostgreSQL N+1 queries on work order lists | Medium | High | Eager-load associations; add query logging in dev |
| Expo SDK 53 breaking changes | Low | Medium | Pin SDK version; test on both iOS and Android before upgrading |

---

## 10. Why This Approach Wins

### For PaiBox the Business

- **Faster time-to-value:** Structured 90-day plan with clear deliverables each month
- **AI that earns trust:** Confidence-gated automation means the system never goes rogue; humans stay in control until accuracy is proven
- **Data flywheel:** Every AI decision captured → feedback loop → system improves over time

### For the Engineering Team

- **No surprises:** Explicit conventions (PR format, migration naming, cache TTLs) reduce cognitive overhead
- **Resilient by default:** Reconnection logic, retry queues, and offline support built in from the start
- **Documented decisions:** ADRs mean future engineers understand *why*, not just *what*

### For the End User

- **Real-time everywhere:** Property managers see live status without refreshing
- **Proactive insights:** Predictive maintenance and vendor scorecards make PaiBox a strategic tool, not just a ticketing system
- **Consistent communication:** AI-drafted messages maintain quality at scale

---

## Appendix: Technology Quick Reference

### Environment Setup Commands

```bash
# Backend
./mvnw spring-boot:run -Dspring-boot.run.profiles=local

# Frontend
npx expo start --dev-client

# Lambda local testing
cd lambda/diagnostic-agent
python -m pytest tests/ -v

# Database migrations
./mvnw flyway:migrate -Dflyway.url=jdbc:postgresql://localhost:5432/paibox
```

### Key Environment Variables

```env
# AWS
AWS_REGION=us-east-1
AWS_BEDROCK_MODEL_ID=anthropic.claude-3-5-sonnet-20241022-v2:0
AWS_S3_BUCKET=paibox-documents

# Twilio
TWILIO_ACCOUNT_SID=ACxxxxxxxx
TWILIO_AUTH_TOKEN=xxxxxxxx
TWILIO_PHONE_NUMBER=+1xxxxxxxxxx

# Spring Boot
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/paibox
SPRING_REDIS_HOST=localhost
SPRING_REDIS_PORT=6379
```

---

*This document represents my proposed approach as a Founding Contract Engineer candidate. I'm ready to adapt, reprioritize, and go deeper on any section based on PaiBox's actual roadmap and constraints. I ship fast, communicate clearly, and treat your codebase like it's mine.*
