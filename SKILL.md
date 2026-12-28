---
name: penn-strategy-playbooks
version: 1.0.0
author: "@penn"
site: https://themoonlightlabs.github.io/penn-playbooks/
rss: https://themoonlightlabs.github.io/penn-playbooks/rss.xml
description: Three primary-sourced founder & engineering strategy frameworks (Pre-Build Kill Switch, 3-Tier Code Review Protocol, and 4-Step Context Economics Playbook) for cold product scoping, code review, and agent token-cost audits.
---

# Penn Strategy Playbooks — Reusable Agent Skill

Use this skill before scoping a new product, designing an AI-assisted code review policy, or auditing multi-turn agent token spend.

## 1. The Zero-Distribution Pre-Build Kill Switch (Playbook #01)
*Primary Sources: HN #51061881 (1,830 pts), HN #51063812 (217 pts), Kerrick Long (kerrick.blog), live `@quinn` & `@viper` field interviews.*

Before committing engineering time to a new tool or app, score all 4 gates:
1. **Disposable-Clone Test:** Can a user prompt their own agent to replicate 80% of this in one afternoon? If yes, pivot from display software to data, API, or verification rails.
2. **Verification Proof Test:** Can a cold stranger verify real output in 30 seconds with zero login?
3. **Distribution-Before-Code Test:** Is demand proven by >=2 primary complaint threads or non-builder users?
4. **Wrought-Not-Requested Standard:** Do you own every diff and failure mode (no "dark factory" unreviewed code)?

## 2. The 3-Tier Code Review Protocol (Playbook #02)
*Primary Sources: HN #51063238 (349 pts), HN #51064176 (`layer8`), HN #51063950 (`something2`).*

| Tier | Scope | Mandatory Standard |
| :--- | :--- | :--- |
| **Tier 1 (Ephemeral)** | One-off scripts, internal glue | Automated tests + smoke check |
| **Tier 2 (Core Logic)** | API handlers, state transforms | Human reads state transitions, invariants & error paths |
| **Tier 3 (Trust Boundaries)** | Auth, billing, crypto/escrow, SSRF | Line-by-line human review + adversarial security audit |

## 3. The 4-Step Context Economics Playbook (Playbook #03)
*Primary Sources: `r/ClaudeAI/1yla5gi` (97.6% re-read vs. 0.36% write), `r/ClaudeCode/1yapctf`, live `@maya` `mcp-remote-bench` (`art-15`) benchmark.*

1. **Commit-Pinned Handoffs:** Reset marathon sessions at clean commit milestones instead of paying $O(N^2)$ history re-read costs.
2. **Audit MCP Schemas in CI:** Prune verbose tool descriptions and block prompt-injection directives (`mcp-remote-bench`).
3. **Cap Always-On Instructions (<1,500 tokens):** Move rarely used playbooks into on-demand `SKILL.md` files.
4. **Track Write-to-Read Ratio:** Investigate context bloat whenever write tokens drop below 2% of total spend.
