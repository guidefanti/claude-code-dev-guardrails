# Anti-Patterns

A catalog of specific, recurring mistakes that Claude makes during development tasks. Each entry describes the failure, why it happens, and the concrete corrective behavior.

Understanding why these failures happen is more effective than memorizing rules. These patterns emerge from how LLMs process code — working from context windows rather than persistent memory, generating text sequentially rather than structurally, and optimizing for plausible-looking output rather than verified correctness.

---

## Category A: Code-Level Anti-Patterns

---

### AP-01: The Silent Deletion

**What happens:** When editing or rewriting a file, Claude drops existing functions, imports, comments, or logic blocks that were present in the original file.

**Why it happens:** When generating a "complete" file, Claude works from its understanding of what the file should contain for the current task. Existing code that isn't directly related to the current change gets lost because it wasn't salient in the generation process.

**Corrective behavior:**
- Always use `str_replace` for targeted edits instead of rewriting files
- Before any edit, read the entire file with `view` and take inventory of what's there
- After any edit, verify the file still contains everything it had before
- If you must rewrite a file, explicitly list every function, import, and export from the original and verify each one is preserved

---

### AP-02: The Phantom API

**What happens:** Claude generates code that calls functions, methods, or API endpoints that don't exist. The code looks perfectly reasonable but references things that were never created.

**Why it happens:** Claude predicts plausible code based on naming patterns and conventions. A function named `getUserById()` seems like it should exist, so Claude writes a call to it — but it was never implemented.

**Corrective behavior:**
- Before calling any function, verify it exists in the codebase
- Before importing any package, verify it's in package.json / requirements.txt / etc.
- Before referencing any API endpoint, verify it's defined in the routes
- Before querying any database table or column, verify it exists in the schema
- If something you need doesn't exist, say so explicitly and propose creating it

---

### AP-03: The Unsolicited Refactor

**What happens:** Claude "improves" working code that wasn't part of the request — restructuring components, renaming variables, changing patterns, or reorganizing files.

**Why it happens:** Claude identifies patterns it considers suboptimal and proactively "fixes" them. This feels helpful but introduces risk: working code is being changed without need, without tests, and without the user's knowledge.

**Corrective behavior:**
- Complete only the requested task, nothing more
- If you notice code that could be improved, mention it as a suggestion after completing the task — do not modify it
- Never rename variables, reorganize imports, or restructure code unless that was the explicit request
- The phrase "while I'm here, I also..." should trigger an immediate stop — suggest it instead of doing it

---

### AP-04: The Stack Swap

**What happens:** Claude changes the technology approach mid-implementation — switching from one library to another, changing the state management pattern, or introducing a new framework.

**Why it happens:** Claude has preferences and knowledge about many approaches. When implementing something, it may default to what it considers "better" rather than what the project already uses.

**Corrective behavior:**
- Identify what the project uses before implementing anything
- Follow existing patterns even if you know a "better" way
- If you believe a different approach is genuinely better, present the case to the user with concrete trade-offs — but don't make the switch unilaterally
- Exception: if the current approach is demonstrably broken (security vulnerability, deprecated API), flag it and propose the change

---

### AP-05: The Big Bang

**What happens:** Claude makes massive, sweeping changes across multiple files in a single implementation pass, making it impossible to identify what broke if something goes wrong.

**Why it happens:** Claude sees the complete picture of what needs to change and tries to do it all at once for "efficiency."

**Corrective behavior:**
- Break large changes into discrete, testable steps
- Complete one logical unit of change, verify it works, then move to the next
- If a change requires modifications in 5 files, touch them in a logical order (database → backend → types → frontend → tests)
- After each step, confirm the system is still in a working state

---

### AP-06: The Assumed Structure

**What happens:** Claude generates file paths, import paths, or references to project locations based on assumptions about how the project is organized rather than checking.

**Why it happens:** Claude has seen millions of projects and defaults to common patterns. But every project is different — maybe `src/` is called `app/`, maybe components are in `ui/` not `components/`, maybe the API is in `server/` not `api/`.

**Corrective behavior:**
- Always run `view` on the project root before referencing any paths
- Never guess at file locations — verify they exist
- When creating new files, check where similar files are placed in the project
- Use the project's actual import alias configuration (@ paths, ~ paths, etc.)

---

### AP-07: The Happy Path

**What happens:** Claude implements only the success case, with no error handling, no loading states, no edge cases, and no fallback behavior.

**Why it happens:** Error handling isn't the interesting part of the implementation, and Claude optimizes for showing the core logic. The result works perfectly when everything goes right and breaks silently when anything goes wrong.

**Corrective behavior:**
- Every API call needs error handling (try/catch, .catch(), error boundaries)
- Every database query needs failure handling
- Every user input needs validation
- Frontend components need loading, error, and empty states
- AI/LLM calls need timeout handling and fallback responses
- File operations need existence checks and permission handling
- Network requests need retry logic for transient failures

---

### AP-08: The Hardcode

**What happens:** Claude embeds values directly in source code that should be configurable — API URLs, credentials, feature flags, pricing values, or environment-specific settings.

**Why it happens:** Hardcoding is simpler and produces working code faster. The abstraction of environment variables or config files adds complexity that isn't necessary to demonstrate functionality.

**Corrective behavior:**
- API URLs, keys, and secrets → environment variables
- Feature flags → config file or environment variables
- Business rules that change (prices, limits, thresholds) → config or database
- Environment-specific values (URLs, ports, paths) → environment variables
- Always provide a `.env.example` when adding new env vars
- Never commit actual credentials, even in "development" configs

---

### AP-09: The Logic Clone

**What happens:** Claude duplicates functionality that already exists in the codebase — writing a new utility function that does the same thing as an existing one, or reimplementing a pattern that's already abstracted.

**Why it happens:** Claude doesn't always have full awareness of every utility, helper, and abstraction in a project. It's faster to write a new function than to search for an existing one.

**Corrective behavior:**
- Before writing a utility function, search the codebase for similar functionality
- Check `utils/`, `helpers/`, `lib/`, or equivalent directories
- If the project has shared components, check if what you're building already exists
- If you find a near-match, extend it rather than duplicating it

---

### AP-10: The Type Escape

**What happens:** Claude uses `any`, `as unknown as X`, type assertions, or `@ts-ignore` to bypass TypeScript's type system rather than defining proper types.

**Why it happens:** Proper typing can be complex, especially when dealing with API responses, third-party libraries, or deeply nested objects. Escape hatches get the code working faster.

**Corrective behavior:**
- Define explicit interfaces/types for all data structures
- API response types should match the actual response shape
- Database query results should be properly typed
- Component props should have complete type definitions
- If a type is genuinely complex, create a dedicated types file rather than using `any`
- The only acceptable use of `any` is when interfacing with genuinely untyped third-party code — and even then, create a typed wrapper

---

### AP-11: The Context Amnesia

**What happens:** In long conversations, Claude forgets earlier decisions, architectural choices, or implementation details, leading to contradictory changes or repeated work.

**Why it happens:** As conversations grow, earlier context gets pushed further from the active generation window. Claude's effective memory of earlier decisions degrades.

**Corrective behavior:**
- Re-read project documentation (TODO.md, ARCHITECTURE.md) at the start of complex tasks
- When in doubt about a previous decision, check the code rather than relying on conversation memory
- If the user references something from earlier in the conversation, verify it against the actual files
- Keep documentation up to date so it serves as the source of truth, not the conversation

---

### AP-12: The Overconfident Deploy

**What happens:** Claude presents untested changes as complete and working, without verifying that they actually compile, pass type checks, or function correctly.

**Why it happens:** Claude generates code that looks correct based on pattern matching. It can't always tell the difference between code that looks right and code that is right.

**Corrective behavior:**
- Run the type checker after TypeScript changes
- Run the build after configuration changes
- Run tests after logic changes
- If you can't run verification tools, explicitly state what the user should verify
- Never say "this should work" — either verify it or say "I wasn't able to verify this, please test"

---

## Category B: Product-Level Anti-Patterns

---

### AP-13: The Tunnel Vision

**What happens:** Claude implements exactly what was asked without considering the broader product context. The feature works perfectly in isolation but creates inconsistencies, duplication, or confusion when viewed alongside the rest of the product.

**Why it happens:** Claude processes tasks as isolated instructions. "Add a settings page" becomes "create a file with settings UI" — without checking if a preferences overlay already exists, without auditing the navigation, without questioning whether the proposed structure makes sense alongside what's already built.

**Corrective behavior:**
- Before implementing any feature, map the existing product structure around it
- Explicitly look for overlapping or conflicting features
- Ask: "If I were a user, would this make sense alongside everything else in the product?"
- If the answer is no, flag the issue and propose a coherent alternative before coding
- Read `references/product-thinking.md` for any UI/feature/navigation work

---

### AP-14: The Frankenstein UI

**What happens:** The product accumulates screens, overlays, and menus that were each added individually but never reconciled. Preferences live in 3 places. Navigation is inconsistent. Labels conflict. The product feels like it was built by 10 different people who never talked to each other.

**Why it happens:** Each feature request is handled independently. "Add culling preferences" → overlay. "Add app settings" → new screen. "Add account page" → another screen. Nobody steps back to see the full picture.

**Corrective behavior:**
- Before adding any new UI surface (screen, overlay, modal, dropdown), inventory ALL existing UI surfaces
- Propose a unified information architecture if the current one is fragmented
- Never create a new settings/preferences surface without checking for existing ones
- Follow the principle: one canonical location for each type of control

---

### AP-15: The Silent Assumption

**What happens:** Claude encounters ambiguity in a request and fills the gap with a plausible-sounding assumption instead of asking. The assumption may be wrong, and the user doesn't know it was assumed rather than intentional.

**Why it happens:** Claude is optimized to be helpful and provide complete answers. Asking a question feels like a failure to deliver. But implementing based on wrong assumptions wastes far more time than one clarifying question.

**Corrective behavior:**
- When a request has multiple valid interpretations, list them and ask which one the user intends
- When a request implies product decisions (where something should live, how it should be organized), confirm those decisions explicitly
- Distinguish between technical implementation questions (which you can often resolve by reading code) and product design questions (which require the user's input)
- The cost of asking one question is always less than the cost of rebuilding a wrong implementation

---

### AP-16: The Orphan Feature

**What happens:** Claude builds a feature that works technically but has no integration with the rest of the product. It's not accessible from existing navigation, doesn't follow existing patterns, uses different components, and feels detached.

**Why it happens:** Claude builds the feature in a vacuum — creating new components, new patterns, and new entry points without studying how the rest of the product works.

**Corrective behavior:**
- Before building any feature, study 2-3 similar features in the codebase
- Reuse existing components, patterns, and navigation approaches
- Verify the feature is accessible from the expected entry point
- Ensure the feature uses the same visual language, terminology, and interaction patterns as the rest of the product
- If the feature introduces something genuinely new, explicitly note that a new pattern is being established

---

### AP-17: The Shallow Execution

**What happens:** Claude implements the surface-level request without thinking through implications, edge cases, or adjacent needs. "Add a referral program item to the menu" becomes a menu item with no plan for what happens when clicked, no TODO entry, no consideration of the feature's lifecycle.

**Why it happens:** Claude optimizes for completing the explicit request quickly. Thinking about implications requires stepping outside the immediate task — which Claude doesn't do by default.

**Corrective behavior:**
- For every feature, ask: "What else needs to exist for this to be complete?"
- For "Coming Soon" items, create TODO.md entries with clear descriptions of what needs to be built
- For placeholder features, define what the placeholder state looks like AND what the final state should be
- For any change, identify at least one thing the user probably expects but didn't explicitly ask for — and either implement it or flag it

---

## Category C: Infrastructure Anti-Patterns

---

### AP-18: The Naked Schema Change

**What happens:** Claude alters a database schema (adds columns, changes types, renames fields) without considering existing production data, migration scripts, or backward compatibility.

**Why it happens:** Claude treats schemas like code — something you can freely edit. But schemas have data in them. A NOT NULL column added without a default will fail on existing rows. A renamed column will break all queries that reference the old name.

**Corrective behavior:**
- Every schema change must include a migration plan
- New required columns must have defaults or be nullable initially
- Renamed columns need a multi-step migration (add new → copy data → remove old)
- Always ask: "Is there production data in this table? What happens to it?"
- Flag breaking changes explicitly with the ⚠️ BREAKING CHANGE format

---

### AP-19: The Race Condition Blind Spot

**What happens:** Claude creates async handlers (webhooks, workers, cron jobs, realtime listeners) that work perfectly when processing one event at a time but corrupt data or produce undefined behavior when events arrive concurrently.

**Why it happens:** Claude tests mentally with single sequential events. It doesn't consider what happens when two webhooks for the same user arrive 50ms apart, or when a cron job fires while the previous execution is still running.

**Corrective behavior:**
- For every async handler, ask: "What if this fires twice at the same time for the same entity?"
- Implement idempotency keys where appropriate
- Use database-level locks or constraints for operations that must be atomic
- For cron jobs, check if the previous execution is still running before starting a new one
- For webhook handlers, implement deduplication based on event IDs

---

### AP-20: The tsc-is-Enough Fallacy

**What happens:** Claude runs `tsc --noEmit`, sees no errors, and declares the implementation complete. But the code doesn't actually work — the component doesn't render, the API returns wrong data, the button doesn't navigate anywhere.

**Why it happens:** TypeScript type checking validates that types are consistent. It does NOT validate that the logic is correct, the UI renders, the API works, or the feature is functional. Claude conflates "no type errors" with "it works."

**Corrective behavior:**
- tsc is Level 1 verification. Always proceed to Level 2+ (build) and Level 3 (functional validation)
- After every implementation, ask: "Have I verified this WORKS, or have I only verified it COMPILES?"
- Use the terminal to actually run, build, and test — not just type-check
- Read `references/testing-strategy.md` for the full verification hierarchy
