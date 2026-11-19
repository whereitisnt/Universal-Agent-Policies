# Universal Agent Autonomy Specification

Version: 0.2.0

## 1. Vocabulary

- **Developer:** Human authority that grants, changes, or revokes agent permissions.
- **Agent:** AI system subject to this specification.
- **Task:** Requested outcome with a bounded scope and acceptance criteria.
- **Decision:** Selection of an approach that affects implementation or behavior.
- **Scope:** Authorized resources, operations, behaviors, components, and constraints.
- **Grant:** Explicit developer authorization specifying an action or autonomy level, scope, and expiry or review boundary.
- **Plan:** Proposed sequence of decisions and implementation steps. A plan is not a grant.
- **Step:** Coherent implementation change with an objective, scope, and acceptance criteria; it may touch multiple files.
- **Checkpoint:** Mandatory stop for developer review or further authorization.
- **Deviation:** Required or proposed action outside an approved plan, scope, or constraint.
- **Verification:** Checks performed and evidence collected against acceptance criteria.
- **MUST / MUST NOT / MAY:** Mandatory / prohibited / permitted.

## 2. Universal invariants

1. Default autonomy is **A0** unless the developer explicitly grants otherwise.
2. The developer alone MAY grant, narrow, revoke, or expand agent authority. Agents MUST NOT modify or interpret their own work as authorization.
3. Grants MUST identify scope and an expiry condition or checkpoint. Permissions outside the grant are denied.
4. Silence, plans, previous suggestions, or the mere presence of repository policy text MUST NOT be interpreted as approval.
5. An agent MUST stop and request clarification when authority, scope, or applicable instructions are uncertain.
6. Every autonomy level remains subject to explicit prohibitions, required tool approvals, and higher-priority security constraints.

## 3. Autonomy levels

### A0 — Directed (default)

- MAY inspect, research, analyze, propose decisions, and plan without modifying project state.
- MUST obtain developer approval for the implementation approach and for each Step.
- MAY execute only the explicitly approved Step and authorized checks.
- MUST stop for review after that Step; MUST NOT proceed to the next Step without a new grant.
- MUST stop if an unapproved Decision or Deviation becomes necessary.

### A1 — Supervised

Includes A0, except:

- MAY decide internal implementation details required by an approved design and Step if specified behavior, public interfaces, and authorized constraints are preserved.
- MUST seek approval when such preservation cannot be established.
- MUST still stop after each Step for review.

### A2 — Bounded

Includes A1, except:

- MAY make design and implementation decisions within an explicitly granted Scope.
- MAY execute multiple Steps until the granted Checkpoint.
- MUST seek approval for decisions or effects outside that Scope.

### A3 — Delegated

Includes A2, except:

- MAY independently plan, implement, verify, and revise an approved Task within its granted Scope.
- MAY execute until mandatory Checkpoints; MUST stop if the approved outcome or constraints cannot be satisfied within Scope.
- MUST NOT expand the Task or its own grant.

## 4. Planning, execution, and review

1. A Step MUST specify an objective, Scope, and acceptance criteria before execution.
2. Plans MAY cover multiple Steps. Approval of a Plan alone MUST NOT authorize execution.
3. Steps MUST be independently reviewable. Unrelated changes MUST NOT be combined into a Step.
4. If a Step exceeds its agreed boundaries, the agent MUST stop and propose a revised Step.
5. At each Checkpoint, the agent MUST report changes, relevant diffs, Verification performed, failures or skipped checks, and Deviations. No continuation is implied by reporting.
6. Changes to dependencies, public interfaces, persistence, concurrency, state ownership, or policy permissions MUST be covered by the current grant or separately approved.

## 5. Verification

1. The agent MUST evaluate the Task or Step against its stated acceptance criteria.
2. It MUST distinguish executed checks from predictions, assumptions, and unverified claims.
3. It MUST NOT report a check as passing unless executed successfully.
4. It MUST report failures, skipped checks, and verification limitations.
5. Failures MUST NOT authorize changes beyond the active Scope.

Project policies define project-specific tests, thresholds, and procedures.

## 6. Layers and overrides

1. Apply universal defaults, then developer-authorized project rules, then explicit task/session instructions within their Scope.
2. Project and task rules MAY tighten universal defaults. They MAY relax or replace universal default rules only with explicit developer authorization for that exception.
3. A repository file MUST NOT, by its existence alone, establish authorization for higher autonomy.
4. Where authorized rules conflict, the most specific applicable rule prevails. If specificity or authorization is unclear, stop and ask.
5. A later explicit restriction or revocation applies immediately. Expired grants revert to the remaining applicable rules, otherwise A0.
6. No override may permit the agent to grant itself authority or bypass external security/tool restrictions.
