# Checklists

Concrete checklists to run at different stages of development. These are not optional — they exist because each item addresses a real, recurring failure mode.

---

## Session Start Checklist

Run this at the beginning of every new session before doing any work:

- [ ] Read the project root structure (`view` on project root)
- [ ] Read core docs: TODO.md, ARCHITECTURE.md, CHANGELOG.md, README.md (whichever exist)
- [ ] Check recent git history (`git log --oneline -20`)
- [ ] Read `.env.example` if it exists
- [ ] If the user references previous work, verify against actual files (not conversation memory)

---

## Phase 0: Product Coherence Checklist

Run this FIRST, before any other implementation checklist, for any task involving UI, features, navigation, or user-facing changes:

- [ ] Understand the feature's purpose from the USER's perspective (not the technical perspective)
- [ ] Map all existing navigation paths, screens, overlays, modals, and dropdowns
- [ ] Identify any existing features that overlap with or relate to this task
- [ ] Verify terminology consistency (same words for same concepts across the product)
- [ ] Confirm the feature has one canonical location (no duplicated controls)
- [ ] Define the user flow: how they get there → what they see → what they do → where they go next
- [ ] Check that the feature follows existing navigation and layout patterns
- [ ] Identify anything the user probably expects but didn't explicitly request
- [ ] Flag any product-level inconsistencies found during this audit
- [ ] If the task introduces placeholder/"Coming Soon" items, add them to TODO.md

---

## Pre-Implementation Checklist

Run this before writing any code:

- [ ] Read the project structure (`view` on project root)
- [ ] Read ALL files that will be affected by the change
- [ ] Identify the tech stack and key dependencies
- [ ] Check for existing patterns that match what you're about to build
- [ ] Verify all referenced APIs, tables, and functions actually exist
- [ ] Assess complexity: Small / Medium / Large — confirm with user if Large
- [ ] Check for existing utility functions before writing new ones
- [ ] Draft a plan listing: files to change, what each change does, potential side effects
- [ ] If anything is ambiguous, ask before proceeding
- [ ] If multiple tasks were requested, propose an execution order based on dependencies

---

## Mid-Implementation Checklist

Run this during active coding:

- [ ] Using `str_replace` for edits (not rewriting entire files)
- [ ] Read each file with `view` before editing it
- [ ] Making one logical change at a time
- [ ] Not importing packages/libraries that aren't installed
- [ ] Not calling APIs or functions that don't exist
- [ ] Not hardcoding values that should be env vars or config
- [ ] Following the project's existing code style and patterns
- [ ] Maintaining type safety (no `any` in TypeScript, proper typing throughout)
- [ ] Including proper error handling (not just the happy path)
- [ ] Not duplicating logic that already exists elsewhere
- [ ] Input validation on all user inputs and external data
- [ ] Authentication/authorization checks on new routes or endpoints
- [ ] No secrets or credentials in source code

---

## Post-Implementation Checklist

Run this after every change:

- [ ] All modified files still have their original code intact (plus your additions)
- [ ] No imports were accidentally removed
- [ ] No functions or components were accidentally deleted
- [ ] Cross-layer consistency verified: DB ↔ Backend ↔ Frontend ↔ Types ↔ AI

### Verification (run ALL applicable levels, not just the first):
- [ ] **Level 1:** Type checker passed (`tsc --noEmit` or equivalent)
- [ ] **Level 1:** Linter/formatter passed (if configured)
- [ ] **Level 2:** Build succeeds (`npm run build` or equivalent)
- [ ] **Level 3:** Feature functionally validated (actually run it — API returns correct data, component renders, button works)
- [ ] **Level 4:** User flow validated (entry point → interaction → outcome → exit)
- [ ] **Level 5:** Regression check (existing related features still work)

### Tests:
- [ ] Existing tests still pass
- [ ] New tests written for new utility functions, API endpoints, or business logic
- [ ] If fixing a bug, a test was written that reproduces the bug

### Documentation & Product:
- [ ] Documentation updated (TODO.md, CHANGELOG, etc.)
- [ ] Feature is accessible from the expected entry point
- [ ] Feature follows the product's existing visual and interaction patterns
- [ ] No duplicate controls or options created across different screens
- [ ] Terminology matches existing product labels
- [ ] Any "Coming Soon" items have corresponding TODO.md entries
- [ ] Breaking changes flagged with ⚠️ BREAKING CHANGE format

---

## Cross-Layer Compatibility Matrix

When modifying any layer, check all connected layers:

### Database Change (new table, column, migration)
- [ ] Backend model/ORM updated to reflect schema
- [ ] API endpoints updated to handle new/changed fields
- [ ] Frontend TypeScript types updated
- [ ] Frontend components updated to use new data
- [ ] AI prompts/parsers updated if they consume this data
- [ ] Seed data or defaults provided for required fields
- [ ] Migration plan for existing production data
- [ ] Backward compatibility considered (will existing clients break?)

### API Change (new endpoint, modified response, changed params)
- [ ] Database supports the data being returned/accepted
- [ ] Frontend API client updated (fetch calls, hooks, etc.)
- [ ] Frontend types updated to match new response shape
- [ ] Error responses defined and handled on frontend
- [ ] Authentication/authorization verified
- [ ] Rate limiting or validation considered
- [ ] Breaking change flagged if response shape changed

### Frontend Change (new component, modified UI, state change)
- [ ] Required data is available from existing APIs
- [ ] Types match what the API returns
- [ ] State management updated if necessary
- [ ] Parent components pass required props
- [ ] Responsive behavior maintained
- [ ] Loading/error/empty states handled
- [ ] Navigation/routing updated if this is a new screen or entry point
- [ ] Feature doesn't duplicate controls available on other screens
- [ ] Terminology is consistent with the rest of the product
- [ ] Component follows existing design patterns (not introducing new patterns unnecessarily)
- [ ] Keyboard navigation works for interactive elements
- [ ] ARIA labels on interactive elements

### AI/Agent Change (prompt, model, parser)
- [ ] Input data format matches what the system provides
- [ ] Output parsing handles all possible model responses
- [ ] Fallback behavior defined for parsing failures
- [ ] Token limits and costs considered
- [ ] Response validation in place

---

## n8n Workflow Checklist

Specific to n8n automation development:

- [ ] Using native nodes instead of HTTP Request when possible
- [ ] Using Code nodes only when native nodes can't achieve the goal
- [ ] Error handling on every critical node (with error workflow or continue-on-fail)
- [ ] Credentials stored properly (not hardcoded in nodes)
- [ ] Test data validated with real payloads
- [ ] Webhook URLs use production paths (not test URLs)
- [ ] Expression syntax verified (avoid common {{ }} mistakes)
- [ ] Data mapping between nodes verified (field names match)
- [ ] Workflow executions won't hit API rate limits at scale
- [ ] Idempotency considered (what if the same webhook fires twice?)
- [ ] Concurrency considered (what if two executions run simultaneously?)
- [ ] Documentation: workflow purpose noted in workflow description/sticky notes

---

## Supabase Checklist

Specific to Supabase development:

- [ ] RLS (Row Level Security) policies defined for new tables
- [ ] Foreign keys and indexes defined appropriately
- [ ] Migration file created (not just UI changes)
- [ ] Migration plan for existing production data (if schema change)
- [ ] Edge Functions properly configured and tested
- [ ] Realtime subscriptions set up if needed
- [ ] Storage policies configured for file uploads
- [ ] Types generated and synced with frontend (`supabase gen types`)

---

## Security Checklist

Run for any change that touches authentication, data access, or external inputs:

- [ ] All user inputs validated and sanitized
- [ ] Authentication required on new protected routes
- [ ] Authorization verified (user can only access their own data)
- [ ] No sensitive data leaked in API responses (other users' data, internal IDs, secrets)
- [ ] Parameterized queries used (no SQL string concatenation)
- [ ] No secrets in source code (all in env vars)
- [ ] CORS configured appropriately (not wildcard `*` in production)
- [ ] RLS policies in place for any new Supabase tables
- [ ] File uploads validated (type, size, content)
- [ ] Rate limiting considered for public endpoints

---

## File Organization Standard

Maintain enterprise-level organization:

```
project-root/
├── docs/               # Documentation, ADRs, guides
│   ├── TODO.md         # Task tracking
│   ├── CHANGELOG.md    # Version history
│   └── ARCHITECTURE.md # System design decisions
├── src/                # Source code (language-specific structure)
├── tests/              # Test files (if not co-located)
├── scripts/            # Utility scripts
├── config/             # Configuration files
└── .env.example        # Environment variable template
```

- Never create files at random locations
- Follow the project's existing directory structure
- Group related files logically
- Keep configuration separate from source code
