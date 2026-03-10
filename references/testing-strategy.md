# Testing Strategy

A framework for verifying that code actually works — not just that it compiles. This reference exists because the single most common failure mode is: Claude runs `tsc --noEmit`, sees no errors, declares victory, and the feature is broken.

**"It compiles" ≠ "It works." TypeScript catches type mismatches. It does not catch wrong logic, missing routes, broken navigation, empty renders, or bad user experiences.**

---

## The Verification Hierarchy

Every implementation must be verified at ALL applicable levels, in order. Do not skip levels.

### Level 1: Static Analysis (always, no exceptions)

What it catches: type errors, syntax errors, unused variables, import resolution.

```bash
# TypeScript
npx tsc --noEmit

# ESLint (if configured)
npx eslint src/ --quiet

# Rust
cargo check

# Python
python -m py_compile script.py
mypy script.py  # if configured
```

**This is the floor. Stopping here is a failure.**

### Level 2: Build Verification (always for non-trivial changes)

What it catches: bundling errors, missing modules, configuration issues, dead code that breaks at build time.

```bash
# Frontend (React, Next.js, Vite, etc.)
npm run build

# Tauri
cargo tauri build --debug

# Python packages
pip install -e .

# n8n workflows
node -e "const w = JSON.parse(require('fs').readFileSync('workflow.json','utf8')); console.log('Nodes:', w.nodes?.length || 0)"
```

### Level 3: Functional Validation (mandatory for any feature work)

What it catches: logic errors, wrong behavior, missing functionality, broken flows.

**This is where most Claude sessions fail.** They stop at Level 2. Level 3 requires actually running the code and checking the output.

**For API endpoints:**
```bash
# Start the dev server, then test
curl -s http://localhost:3000/api/endpoint | jq .
curl -s -X POST http://localhost:3000/api/endpoint \
  -H "Content-Type: application/json" \
  -d '{"field": "value"}' | jq .
```

**For database changes:**
```bash
# Verify migration applies
npx supabase db push --dry-run

# Verify schema
npx supabase db dump --schema public | grep "table_name"

# Test query
psql $DATABASE_URL -c "SELECT * FROM new_table LIMIT 5;"
```

**For UI components (when dev server is available):**
- Start the dev server
- Navigate to the feature
- Verify it renders (no blank screens, no console errors)
- Interact with it (click buttons, submit forms)
- Check browser console for errors

**For n8n workflows:**
- Load the workflow JSON in n8n
- Execute with test data
- Verify each node's output matches expectations
- Check that error paths work (not just the happy path)

**For CLI tools / scripts:**
```bash
# Run with test input
python script.py --input test_data.json
node script.js test_input

# Verify output
diff expected_output.json actual_output.json
```

### Level 4: User Flow Validation (mandatory for UI/UX changes)

What it catches: broken navigation, confusing flows, missing states, inconsistent behavior.

Walk through the feature as a real user would:

1. **Entry:** Can the user find and access this feature? Is the navigation correct?
2. **First impression:** Does the screen show the right content? No undefined, no empty states when there should be data?
3. **Core interaction:** Does the primary action work? (button click, form submit, drag-and-drop)
4. **Feedback:** Does the user get feedback? (loading spinner, success message, error message)
5. **Exit:** Can the user navigate away cleanly? Does state persist if it should?
6. **Error path:** What happens with invalid input? Network failure? Missing permissions?
7. **Empty state:** What does it look like with no data?

### Level 5: Regression Check (mandatory when modifying shared code)

What it catches: unintended side effects on existing features.

- If you modified a shared component → verify all consumers still render
- If you modified an API endpoint → verify all clients still work
- If you modified state management → verify all subscribers still receive correct data
- If you modified a database table → verify all queries against it still work
- If you modified navigation → verify all routes still resolve

```bash
# Run full test suite
npm test

# Check for broken imports across the project
npx tsc --noEmit

# If available, run e2e tests
npm run test:e2e
```

---

## When to Write Tests

### Always Write Tests For:

1. **New utility functions or helpers** — These are pure logic. They take input and produce output. They are trivial to test and expensive to debug when broken.

```typescript
// utils/formatPrice.ts
export function formatPrice(cents: number, currency: string): string { ... }

// utils/formatPrice.test.ts
describe('formatPrice', () => {
  it('should format BRL correctly', () => {
    expect(formatPrice(39700, 'BRL')).toBe('R$ 397,00')
  })
  it('should handle zero', () => {
    expect(formatPrice(0, 'BRL')).toBe('R$ 0,00')
  })
  it('should handle negative values', () => {
    expect(formatPrice(-1000, 'BRL')).toBe('-R$ 10,00')
  })
})
```

2. **New API endpoints** — Test happy path + at least one error case.

3. **Data transformations** — Any function that reshapes data (API response → UI model, webhook payload → database record).

4. **Business logic** — Pricing calculations, eligibility rules, validation logic, state machines.

5. **Bug fixes** — When fixing a bug, write a test that reproduces the bug first, then fix it. This prevents regressions.

### Write Tests When Practical For:

- UI components with complex interactions (forms, multi-step wizards, conditional rendering)
- Integration between services (API → database → response)
- Cron jobs and scheduled tasks

### Skip Tests For:

- Pure styling changes (CSS-only modifications)
- Configuration changes (env vars, build config)
- Documentation changes
- When the user explicitly requests speed over coverage

---

## Test Patterns to Follow

### Match the project's existing test framework

If the project uses Vitest, write Vitest tests. If it uses Jest, write Jest tests. If it uses pytest, write pytest tests. Never introduce a new test framework.

### Test file placement

Follow the project's convention. Common patterns:
- `src/utils/format.ts` → `src/utils/format.test.ts` (co-located)
- `src/utils/format.ts` → `tests/utils/format.test.ts` (separate directory)

Check which pattern the project uses before creating test files.

### Test structure

```typescript
describe('[Module/Feature]', () => {
  // Group by behavior
  describe('when [condition]', () => {
    it('should [expected behavior]', () => {
      // Arrange
      const input = { ... }
      
      // Act
      const result = functionUnderTest(input)
      
      // Assert
      expect(result).toEqual(expected)
    })
  })

  // Always include edge cases
  describe('edge cases', () => {
    it('should handle empty input', () => { ... })
    it('should handle null/undefined', () => { ... })
    it('should handle maximum values', () => { ... })
  })

  // Always include error cases
  describe('error handling', () => {
    it('should throw on invalid input', () => { ... })
    it('should return error response on failure', () => { ... })
  })
})
```

---

## The "Actually Run It" Rule

After every implementation, before declaring it complete, ask yourself:

> "Have I VERIFIED this works, or have I only verified it COMPILES?"

If the answer is "compiles only," you are not done. Go back and run Level 3+ verification.

This is the single most impactful testing guardrail. Treat it as non-negotiable.
