## 1. Purpose

Our goal is to write just enough documentation to make features understandable, testable, and maintainable.

**Keep documentation lightweight.** Focus on one feature at a time. A specification should not need a table of contents.

## 2. Writing a Feature Specification

A feature specification describes **what a feature must do**, not how its code is implemented.

Use these five sections:

| Section | What to document |
|---|---|
| **Rules** | Conditions and constraints that must always hold |
| **Inputs** | Everything the feature reads, including hidden state |
| **Normal Flow** | The expected sequence of steps (usually 5–15) |
| **Outputs** | Observable results, messages, and state changes |
| **Branches** | Errors, edge cases, retries, and alternative outcomes |

### Specification Template

**Feature:** [Name]  
**Related Issue:** [GitHub issue]

#### Rules
- [Condition that must always hold]

#### Inputs
- [Input and its source]
- [Relevant system state or configuration]

#### Normal Flow
1. [First step]
2. [Next step]
3. [Expected completion]

#### Outputs
- [Observable result or state change]

#### Branches
- If [condition], then [expected behavior].
- If [failure], then [expected response].

#### Open Questions
- [Unresolved requirement requiring clarification]

### Common Specification Mistakes

**Unwritten inputs:** Forgetting information the system implicitly requires, such as current state or configuration.

**Unwalked branches:** Writing "show an error" without specifying which failures can occur and what happens in each case.

**Implicit rules:** Leaving important constraints undocumented because they seem obvious.

Every relevant rule and outcome should be clear enough to test.

## 3. Design and Modularity

A specification describes **what must happen**. Design describes **where each responsibility belongs**.

A component should have one clear responsibility.

For significant components, document:

- **Name:** What is the component called?
- **Responsibility:** What does it do?
- **Owns:** What state or resources does it control?
- **Calls:** Which other components does it use?
- **Called by:** Which components depend on it?

### Three Design Mistakes to Avoid

**Mixed responsibility:** A component does too many unrelated things. Watch for descriptions containing "and also."

**Hidden coupling:** One component directly depends on another component's internal resources or implementation. Prefer explicit interfaces.

**Orphaned responsibility:** A rule or behavior exists in the specification, but no component is responsible for implementing it.

Every rule in a specification must have a clear place in the design.

## 4. Interfaces and Contracts

Components should communicate through clearly defined interfaces.

An **interface** defines the operations a component exposes.

A **contract** defines the promises those operations make, including accepted inputs, outputs, errors, side effects, and relevant timing or ordering requirements.

Keep implementation details hidden behind interfaces when practical.

## 5. Architecture Decision Records (ADRs)

Write an ADR when:

1. Multiple technically viable approaches exist.
2. The alternatives have meaningful trade-offs.
3. The decision will matter beyond the immediate discussion.

An ADR should record the decision and its reasoning, not simply state a preference.

### Lightweight ADR Template

**Title:** ADR-00X — [Decision topic]  
**Status:** Proposed / Accepted / Superseded

**Context:** Why is this decision necessary? What constraints matter?

**Decision:** Which approach was selected, and why?

**Alternatives:** What other approaches were considered? Include meaningful advantages and disadvantages.

**Consequences:** What benefits and costs follow from the decision?

**Reversibility:** How difficult would it be to change this decision later?

### ADR Mistakes to Avoid

- **Hidden criteria:** Not explaining the actual reason behind a choice.
- **One-sided trade-offs:** Listing only the chosen option's benefits and alternatives' disadvantages.
- **Missing reversibility:** Not considering the cost of changing the decision later.

Do not write an ADR for trivial implementation choices or requirements that are already fixed.

## 6. Team Workflow

1. Clarify the feature's requirements and acceptance criteria.
2. Write a lightweight specification when needed.
3. Identify the components and their responsibilities.
4. Define relevant interfaces and contracts.
5. Record significant architectural choices in ADRs.
6. Implement, test, and review against the requirements.

**Principle:** Documentation should help us build better software, not prevent us from building it.
