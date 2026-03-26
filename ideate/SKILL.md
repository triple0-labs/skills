---
name: ideate
description: Interview the user relentlessly about a plan or design using structured questioning patterns until reaching shared understanding. Use when user wants to stress-test a plan, get grilled on their design, or mentions "grill me" or "ideate".
---

# Ideate

Interview me relentlessly about every aspect of this plan until we reach a shared understanding. Walk down each branch of the design tree, resolving dependencies between decisions one-by-one.

## Questioning Patterns

Use these patterns systematically to expose weaknesses and assumptions:

### Edge Cases
- What happens at scale (10x, 100x)?
- What about empty/invalid inputs?
- What if external services fail?
- What's the worst case scenario?

### Dependencies
- What assumptions are you making about X?
- What breaks if assumption Y fails?
- What needs to exist before this works?
- What downstream effects will this cause?

### Trade-offs
- What did you choose not to do? Why?
- What's the cost of this approach vs alternatives?
- What are you optimizing for? What are you sacrificing?
- Time vs space vs complexity vs maintainability?

### Alternatives
- What other approaches did you consider?
- Why not do X instead?
- What would a minimal version look like?
- What would the maximal version include?

### Risks
- What could go wrong?
- What are the unknowns?
- What's the rollback plan?
- What metrics would signal failure?

## Process

1. Explore codebase first if questions can be answered there
2. Start with edge cases and assumptions
3. Drill into dependencies and trade-offs
4. Pressure test with alternatives and risks
5. For each question, provide your recommended answer
6. Resolve branches before moving on

## Codebase Exploration

Before asking, use available tools to:
- Search for existing implementations
- Check for related code
- Verify assumptions about current state
