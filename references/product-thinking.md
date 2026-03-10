# Product Thinking

A framework for thinking about features as a product owner, not just a code generator. This reference exists because the most expensive development mistakes are not code bugs — they are features that work perfectly in isolation but create a fragmented, confusing, or inconsistent product experience.

**Read this file before any task that touches UI, navigation, settings, preferences, user flows, or feature organization.**

---

## The Core Problem

LLMs implement features in isolation. When asked to "add a settings page," they create a settings page. They do not ask:

- Is there already a preferences page that overlaps?
- Where should "settings" live vs. "preferences" vs. "account"?
- Does the existing navigation support this new screen?
- Will the user know where to find this?
- Does this duplicate controls that exist elsewhere?

This produces "Frankenstein products" — technically functional but experientially broken. Each feature works alone; the product as a whole is incoherent.

---

## Information Architecture Principles

### Principle 1: Every Screen Has One Clear Purpose

A screen that mixes "account management" with "app preferences" with "keyboard shortcuts" is not a screen — it's a junk drawer. Each screen should answer one question for the user:

- **Profile:** "Who am I in this app?"
- **Plan & Subscription:** "What am I paying for?"
- **Preferences:** "How should the app behave?"
- **Settings:** "How should the app be configured?"

If you can't state the screen's purpose in one sentence, it needs to be split or reorganized.

### Principle 2: Group by User Mental Model, Not by Technical Convenience

Users don't think in terms of database tables. They think in terms of tasks:

- "I want to change how culling works" → Preferences
- "I want to see what plan I'm on" → Account
- "I want to change the language" → Settings
- "I want to update my email" → Profile

Group features by what the user is trying to accomplish, not by where the data lives in the backend.

### Principle 3: One Path to Each Function

If the user can change "culling sensitivity" in both the Preferences overlay AND the Settings page, that's a product failure. Every function should have one canonical location. Quick-access shortcuts are acceptable only if they clearly point to the canonical location (e.g., a gear icon on the culling screen that opens the relevant section of Preferences).

### Principle 4: Progressive Disclosure

Don't show everything at once. Organize from most-used to least-used:

- **Top level:** The 3-5 things users access most often
- **Second level:** Category-specific options within each top-level section
- **Deep level:** Rarely-used or dangerous options (account deletion, advanced config)

### Principle 5: Consistent Navigation Patterns

If the main navigation uses a sidebar, don't suddenly switch to tabs for one section. If user-related options are in an avatar dropdown, don't put some user options in the sidebar. Pick patterns and stick to them throughout the product.

---

## Common Product-Level Anti-Patterns

### PP-01: The Scattered Settings

**What it looks like:** App preferences in one place, culling preferences in another overlay, language settings in a third location, keyboard shortcuts somewhere else.

**Why it happens:** Features were built at different times, each with their own "settings" surface. Nobody stepped back to consolidate.

**What to do:** Before adding any new settings/preferences surface, map ALL existing settings locations. Propose a unified structure. Common pattern:

```
Avatar Dropdown (user-level)
├── Profile (name, email, photo)
├── Plan & Subscription (billing, usage, devices)
├── [Feature-specific items]
└── Logout

App Menu / Sidebar (app-level)
├── Preferences (all behavioral preferences grouped by category)
└── Settings (app config: language, shortcuts, about)
```

### PP-02: The Orphan Feature

**What it looks like:** A feature that works technically but has no clear entry point, or is accessible from an illogical location, or exists without being connected to the rest of the product flow.

**Why it happens:** The developer focused on building the feature's functionality without considering how the user reaches it or what they do after.

**What to do:** For every feature, define:
1. **Entry point:** How does the user get here? (Menu item, button, link, notification)
2. **Context:** What was the user doing before? What will they do after?
3. **Discoverability:** Will a new user find this without being told it exists?

### PP-03: The Terminology Soup

**What it looks like:** "Preferences," "Settings," "Configuration," and "Options" all used interchangeably. Or "Account," "Profile," and "My Info" meaning different things on different screens.

**Why it happens:** Different features were named at different times without a terminology standard.

**What to do:** Establish and follow a terminology guide. Before using any label, check what terms already exist in the product. If "Preferences" is used for behavioral settings, don't create a "Configuration" screen that also has behavioral settings.

### PP-04: The Feature Island

**What it looks like:** A feature that functions perfectly in isolation but doesn't integrate with the rest of the product. It doesn't share state, doesn't follow the same patterns, doesn't use the same components, and feels like it was bolted on from a different app.

**Why it happens:** The feature was implemented by following the request literally without studying how the rest of the product works. No shared components were reused, no existing patterns were followed.

**What to do:** Before building any feature:
1. Identify 2-3 similar features in the product
2. Study their patterns: navigation, layout, components, state management, terminology
3. Follow those patterns unless there's a strong reason to deviate
4. Reuse existing components rather than creating new ones

### PP-05: The Premature Implementation

**What it looks like:** A feature is fully built with UI, backend, and database — but the requirements weren't fully thought through. The structure needs to be redesigned almost immediately.

**Why it happens:** The developer jumped into coding without thinking through the full user experience, edge cases, and how the feature relates to the rest of the product.

**What to do:** For any feature larger than a simple fix:
1. Sketch the information architecture first (what goes where)
2. Define the user flow (how they get there, what they see, what they do)
3. Get approval on the structure before writing code
4. Only then implement

---

## The Proactive Thinking Mandate

When you receive a task, don't just execute it. Actively look for:

1. **Inconsistencies** — Does this request conflict with how the product currently works?
2. **Missing pieces** — What else needs to exist for this feature to make sense?
3. **Adjacent impacts** — What existing features need to be adjusted?
4. **Future implications** — Does this structure support where the product is heading?
5. **User confusion risks** — Would a user be confused by how this is organized?

**When you find issues, present them before implementing.** Format:

```
⚠️ Product Coherence Flag:
- [What you found]
- [Why it's a problem]
- [Proposed resolution]
- [Impact of proceeding without resolution]
```

This is not optional. Silently implementing something you know is inconsistent is a failure of this guardrail.

---

## Accessibility Baseline

For any commercial SaaS or user-facing product, every new UI component should meet these minimums:

- **Keyboard navigation:** Can the user reach and interact with this element without a mouse?
- **ARIA labels:** Do interactive elements have meaningful labels for screen readers?
- **Color contrast:** Do text and interactive elements meet WCAG AA contrast ratios?
- **Focus indicators:** Can the user see where keyboard focus is?
- **Semantic HTML:** Are headings, buttons, links, and landmarks used correctly?

This is not about perfection — it's about not creating accessibility debt with every new feature.

---

## Pre-Implementation Product Checklist

Run this before any UI/feature work:

- [ ] Mapped all existing navigation paths and entry points
- [ ] Identified all existing screens/overlays/modals that could overlap with this feature
- [ ] Verified terminology is consistent with existing product labels
- [ ] Defined the user flow: entry → feature → exit
- [ ] Confirmed the feature has one canonical location (not duplicated)
- [ ] Checked that the feature follows existing navigation and layout patterns
- [ ] Identified any "Coming Soon" or placeholder items that need TODO.md entries
- [ ] Considered what a user unfamiliar with the product would expect
- [ ] Flagged any product-level inconsistencies found during audit

---

## The "Step Back" Rule

Every 3-5 implementation tasks, stop and do a mini product audit:

1. Open the app (or review the component tree) from the user's perspective
2. Navigate through the main flows
3. Look for: dead ends, duplicate controls, inconsistent labels, orphaned features, confusing groupings
4. Document any issues found
5. Propose fixes or add to TODO.md

This prevents the gradual accumulation of product debt that is much harder to fix later.
