---
name: attack-chain-builder
description: Links multiple low/medium findings into high/critical exploit chains. Use after vulnerability discovery to find combinations where 1+1=critical. XBOW's core technique — 48-step chains produce the biggest payouts.
---

# Attack Chain Builder

Individual medium findings pay $1K. The same findings chained together pay $50K+. This skill systematically finds those chains.

## Step 1: List All Findings

Gather every finding from the current campaign (from all models/agents):
```
ID | Severity | Type | File/Endpoint | Description
F1 | Medium   | IDOR | /api/users/{id} | Can read other users' profiles
F2 | Low      | Info Disclosure | /api/debug | Stack trace leaks internal IPs
F3 | Medium   | SSRF | /api/fetch-url | Can make server-side requests to arbitrary URLs
...
```

## Step 2: Build the Connection Matrix

For each pair of findings (F1,F2), (F1,F3), (F2,F3), etc., ask:

**"Does finding A enable, amplify, or remove a precondition for finding B?"**

Connection types:
- **ENABLES:** F3 (SSRF) enables access to F2's internal IPs → now SSRF can hit internal services
- **AMPLIFIES:** flash loan availability amplifies a price manipulation finding
- **BYPASSES:** auth weakness bypasses the guard protecting a privileged function
- **CHAINS:** XSS delivers CSRF payload that triggers admin action
- **ESCALATES:** read access (medium) → write access via discovered API → full takeover (critical)

Use `mcp__sequential-thinking__sequentialthinking` for complex chains with 3+ steps.

## Step 3: Known Chain Patterns

Check each combination against these proven high-value patterns:

### Web2 Chains
| Chain | Individual Severities | Combined Severity |
|-------|----------------------|-------------------|
| SSRF → internal API → RCE | Medium + Low → Critical |
| Auth bypass → IDOR → data exfil | Medium + Medium → Critical |
| XSS → CSRF → admin action | Medium + Medium → High/Critical |
| Info disclosure → credential reuse → account takeover | Low + Low → Critical |
| Race condition → duplicate transaction → financial loss | Medium → High |
| GraphQL introspection → hidden mutation → privilege escalation | Low + Medium → High |
| Open redirect → OAuth token theft → account takeover | Low + Medium → Critical |

### Web3/DeFi Chains
| Chain | Individual Severities | Combined Severity |
|-------|----------------------|-------------------|
| Flash loan → price manipulation → pool drain | Amplifier + Medium → Critical |
| Read-only reentrancy → stale oracle → profit extraction | Medium + Medium → Critical |
| Governance flash loan → vote manipulation → treasury drain | Medium + Medium → Critical |
| ERC-4626 donation → share inflation → depositor theft | Medium → High/Critical |
| Proxy storage collision → upgrade hijack → contract takeover | Low + High → Critical |
| Missing slippage check → sandwich → user fund loss | Medium → High |
| Callback reentrancy → double withdraw → fund drain | Medium → Critical |

### LLM/AI Chains
| Chain | Individual Severities | Combined Severity |
|-------|----------------------|-------------------|
| Indirect injection → tool abuse → data exfiltration | Medium + Medium → Critical |
| System prompt leak → crafted injection → safety bypass | Low + Medium → High |
| RAG poisoning → persistent injection → ongoing data theft | Medium + Medium → Critical |
| Multi-turn jailbreak → harmful action → real-world impact | Medium → High/Critical |

## Step 4: Score the Chain

For each identified chain:

1. **Combined CVSS:** Re-score using the FULL attack path, not individual findings
   - Access complexity often decreases (attacker uses step 1 to bypass step 2's guards)
   - Impact often increases (individual read → chained to write → full compromise)

2. **Financial impact:** Use `Skill("financial-flow-analysis")` if the chain touches money

3. **Exploitability:**
   - Can the entire chain execute in one transaction? (atomic = more dangerous)
   - Does it require multiple sessions/interactions? (still valid but lower severity)
   - Are there timing dependencies? (race conditions reduce reliability)

## Step 5: Write the Chain Report

For each viable chain:

```
EXPLOIT CHAIN: [descriptive name]
Severity: [combined CVSS]
Financial Impact: $[amount at risk]

Step 1: [finding F3] — SSRF at /api/fetch-url allows server-side requests
Step 2: [finding F2] — Internal IP leaked at /api/debug reveals 10.0.0.5
Step 3: [new discovery] — Internal service at 10.0.0.5:8080 has no auth
Step 4: [exploitation] — Read database credentials from internal config endpoint
Step 5: [impact] — Full database access including payment records

Individual findings: F3 (Medium) + F2 (Low) + new (N/A)
Combined: Critical (full database compromise, payment data exposure)

PoC: [exact reproduction steps for the full chain]
```

## Anti-patterns

- **Forced chains:** Don't link unrelated findings just to inflate severity. The connection must be real and exploitable.
- **Theoretical chains:** If you can't write a PoC for the full chain, it's not a chain — it's speculation.
- **Duplicate root cause:** Two findings from the same root cause aren't a chain — they're one finding.

## Output

Write `attack-chains.md` in the job directory with:
1. Connection matrix (which findings connect)
2. Each viable chain with full step-by-step and combined severity
3. PoC outline for each chain
4. Findings that don't chain (remain individual submissions)
