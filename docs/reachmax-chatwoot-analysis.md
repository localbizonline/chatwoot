# Decision Framework: Chatwoot CE Fork for ReachMax

## Context

ReachMax replaces BotPenguin as a WhatsApp-first customer engagement SaaS. The previous session produced a comprehensive research document (Option C architecture: Chatwoot CE fork + external AI service via Agent Bot API). This analysis validates that research against the actual Chatwoot codebase, corrects inaccuracies, and provides a small-team-specific recommendation.

---

## Verdict: Option C is Correct — Fork Chatwoot CE

The research document's architecture is sound. Here's the evidence from the code:

---

## 1. Research Document Validation — What's Confirmed

### WhatsApp Channel Layer — CONFIRMED, ACCURATE
- **28 WhatsApp service files** in `app/services/whatsapp/`
- Provider abstraction (`BaseService` → `WhatsappCloudService` + `Whatsapp360DialogService`) is clean
- Session window: `Conversations::MessageWindowService` enforces 24-hour window with `MESSAGING_WINDOW_24_HOURS = 24.hours`
- Template sync: fetches from Meta with pagination, caches in `message_templates` JSONB column
- Template sending: full component support (header media, body params, buttons, copy codes) via `TemplateProcessorService` + `TemplateParameterConverterService`
- Interactive messages: buttons (<=3) and lists (>3) via `create_payload_based_on_items`
- Message dedup via Redis (`MessageDedupLock`, SET NX, 1-day TTL)
- Status tracking: sent/delivered/read/failed from Meta webhooks
- Phone normalization: country-specific (Argentina, Brazil)
- Embedded signup, webhook setup/teardown, health monitoring — all present

### Agent Bot API — CONFIRMED, ACCURATE
- `AgentBot` model: webhook-only (`bot_type: :webhook`), fires events via `AgentBotListener`
- Events: `conversation_resolved`, `conversation_opened`, `message_created`, `message_updated`
- Webhook dispatched via `AgentBots::WebhookJob`
- Bot responds through REST API → `MessageBuilder` → `SendReplyJob` → WhatsApp provider
- Handoff: bot sets conversation `status: 'open'`, agent takes over with full history

### Multi-Tenancy — CONFIRMED, ACCURATE
- Shared DB with `account_id` on every table
- Contact model: 253 lines, phone, email, custom attributes (JSONB), merge, import
- Conversation model: 348 lines, full lifecycle (pending→open→resolved→snoozed)
- Message model: 441 lines, polymorphic sender (User, Contact, AgentBot)

### Captain AI — CONFIRMED, ENTERPRISE-ONLY
- 253 enterprise Ruby files, extensive Captain infrastructure
- CE gets only the preferences controller shell
- Captain data models (Assistant, AssistantResponse, Document, Scenario, CustomTool) are good *reference architecture* for ReachMax AI service design

### Campaign System — CONFIRMED
- One-off campaigns for WhatsApp (`WhatsappOneoffCampaignService`)
- `template_params` JSONB column, ties to inbox

---

## 2. Research Document Correction — The "Interactive Message Bug"

**The research doc's biggest claim is wrong — or at least overstated.**

The document says: *"When a bot tries to send interactive messages via the Agent Bot API, the translation is buggy. Fix: 1-2 days Rails work."*

**What the code actually shows:**

1. `MessageBuilder` (line 140) passes `content_type: @params[:content_type]` directly from API params
2. `WhatsappCloudService#send_message` (line 7) routes on `message.content_type == 'input_select'`
3. There's an **explicit passing test** for bot-sent interactive messages:

```ruby
# spec/controllers/api/v1/accounts/conversations/messages_controller_spec.rb:128-143
it 'creates a new outgoing input select message' do
  create(:agent_bot_inbox, inbox: inbox, agent_bot: agent_bot)
  params = { content_type: 'input_select', content_attributes: { items: [select_item1, select_item2] } }
  post url, params: params, headers: { api_access_token: agent_bot.access_token.token }, as: :json
  expect(response).to have_http_status(:success)
  expect(conversation.messages.first.content_type).to eq(params[:content_type])
end
```

**The path works.** If there's a bug, it's one of:
- The bot not knowing to set `content_type: 'input_select'` (documentation gap)
- Specific payload formatting edge case (items structure)
- A runtime issue that tests don't catch (but unlikely — the code path is straightforward)

**Impact on plan:** This isn't 1-2 days of Rails work. It's likely zero work — just use the API correctly. Budget 0-1 days for verification/edge cases instead of 1-2 days.

---

## 3. What the Research Doc Gets Right That My Initial Analysis Missed

The research document's strongest insight is the **external AI service architecture**. Instead of embedding AI into the Chatwoot fork, your AI service is a separate codebase that:

- Receives webhooks from Chatwoot
- Processes with Claude (session window awareness, template selection, tool calling)
- Responds through Chatwoot's REST API

This is the right call for a small team because:

1. **Chatwoot fork stays thin** — fewer modifications = easier upstream merges
2. **Your IP is portable** — if Chatwoot becomes untenable, swap it out without touching your AI service
3. **Two small codebases > one large modified codebase** — easier to reason about
4. **Hiring flexibility** — your AI service is standard Rails/Python, no Chatwoot knowledge needed

---

## 4. Small Team Adjustments

For a small team, the research doc's phased plan needs tightening:

### What to defer that the doc includes in Phase 1:
- **White-labeling** — the doc puts this in Phase 1, but it's EE territory and not needed for first customers. Ship with Chatwoot branding, add white-label when you have paying customers who demand it.

### What to bring forward:
- **Template creation** — the doc doesn't mention it, but `Whatsapp::CsatTemplateService` already creates templates via Meta's API. Generalizing it is ~1 day of work and gives you a massive differentiator immediately.

### Revised phases for small team:

| Phase | Focus | Timeline |
|-------|-------|----------|
| **1** | Chatwoot CE fork deployed, WhatsApp connected, verify bot interactive messages work, generalize template creation | Weeks 1-2 |
| **2** | ReachMax AI Service: Claude + Agent Bot webhook + session window intelligence + template selection + basic tools + handoff | Weeks 3-6 |
| **3** | AI builder chat + sandbox testing | Weeks 7-12 |
| **4** | Campaign engine, analytics, multi-language | Post-revenue |
| **5** | Visual flow builder (React Flow) | Post-revenue |

---

## 5. Codebase Size Reality Check

The research doc doesn't quantify what you're inheriting. Here's the scale:

- **672 Ruby files** (models, controllers, services, jobs, etc.)
- **1963 Vue/JS files** (agent dashboard, components, stores)
- **111 DB migrations**
- **64 models**, **169 controllers**, **168 services**
- **12 channel types** (you use 1)
- **253 enterprise Ruby files** (you ignore all of these)

**For a small team, the risk isn't that Chatwoot doesn't work — it's that the codebase is large enough to be intimidating.** Mitigations:
- Stay out of code you don't need (11 non-WhatsApp channels, email, web widget)
- Pin to a stable release, don't chase upstream HEAD
- Your custom code goes in clear namespaces (the doc correctly suggests this)
- The AI service is separate — most of your dev time is there, not in the Chatwoot fork

---

## 6. Key Files to Know

### WhatsApp core (what you'll work with):
- `app/models/channel/whatsapp.rb` — channel model, provider delegation
- `app/services/whatsapp/providers/whatsapp_cloud_service.rb` — Meta API integration
- `app/services/whatsapp/providers/base_service.rb` — interactive message building
- `app/services/whatsapp/send_on_whatsapp_service.rb` — outbound routing (template vs session)
- `app/services/whatsapp/incoming_message_base_service.rb` — inbound processing
- `app/services/conversations/message_window_service.rb` — 24-hour window
- `app/services/whatsapp/csat_template_service.rb` — **template creation starting point**
- `app/services/whatsapp/template_processor_service.rb` — template parameter conversion

### Bot integration (your connection point):
- `app/models/agent_bot.rb` — bot model
- `app/listeners/agent_bot_listener.rb` — event dispatch
- `app/builders/messages/message_builder.rb` — message creation (accepts `content_type` + `content_attributes`)

### Infrastructure (what you inherit):
- `app/models/account.rb` (226 lines) — multi-tenancy root
- `app/models/contact.rb` (253 lines) — contact management
- `app/models/conversation.rb` (348 lines) — conversation lifecycle
- `app/models/message.rb` (441 lines) — message model with content types

---

## 7. Final Recommendation

**Proceed with Option C from the research document.** The codebase analysis confirms:

1. The WhatsApp plumbing is **production-quality and battle-tested** — 28 service files you'd spend weeks rewriting
2. The Agent Bot API **works for interactive messages** (the "bug" is overstated)
3. The architecture (external AI service via Agent Bot webhook) is **ideal for a small team** — clean separation, portable IP, thin fork
4. Template creation is **nearly built** — generalize `CsatTemplateService` for a quick win
5. The things that make ReachMax a product (session window intelligence, template selection, AI builder) are **your IP in a separate service** — this is the right place for your development effort

**The one thing I'd add to the research doc's conclusion:** Don't fear the Chatwoot codebase size. You're touching maybe 30 files in the fork. The other 2600+ files are infrastructure that just works. Treat it like a framework, not a codebase you need to understand end-to-end.
