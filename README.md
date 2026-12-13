# Bala | AI Engineering Beyond the Happy Path

**I find what breaks AI systems in production — and show how to fix it.**

Not another collection of AI demos. Real failure scenarios, engineering solutions, and evidence.

I'm a Lead AI/ML Engineer working on enterprise AI systems, mostly in healthcare, where a wrong action is not a bad answer — it's a double-booked patient, a denied claim, money moved from a frozen account.

Every project here starts from a real production edge case. I reproduce the failure, measure how often it happens, then build the deterministic fix and measure again. Positive scenario, negative scenario, fix, numbers.

If you build agents that act in real systems, this is the part demos don't show you.

---

## Start here — Reliable AI Agents Cookbook

**What breaks. Why it breaks. How to fix it.**

A practical collection of production-relevant edge cases and engineering patterns for building more dependable AI systems.

Explore the failures before they become your own.

**[Explore the Cookbook →](https://github.com/balasaikunapareddi/ai-agent-cookbook)**

---

## Where AI breaks — and how to fix it

| Edge case | What breaks | Solution & evidence |
| :--- | :--- | :--- |
| **The transcript looks perfect. The call doesn't.** | Text-only evaluation misses problems in the actual conversation. | [voice-agent-eval-lab](https://github.com/balasaikunapareddi/voice-agent-eval-lab) — Evaluate beyond the transcript. **Transcript: 0/5** |
| **An agent inherits someone else's permissions.** | An unsafe instruction can become an authorized action. | [agent-identity-lab](https://github.com/balasaikunapareddi/agent-identity-lab) — Separate agent identity and scoped permissions. **36/36 vs 0/36** |
| **An agent keeps spending while it works.** | Budget checks come too late. | [agent-budget-controller](https://github.com/balasaikunapareddi/agent-budget-controller) — Enforce spending boundaries during execution. **$6 vs $4.90** |
| **An agent calls a tool it shouldn't.** | Model instructions alone cannot enforce access boundaries. | [agent-tool-firewall](https://github.com/balasaikunapareddi/agent-tool-firewall) — Enforce tool-level policies. **QA Weekly** |
| **A healthcare request looks valid but violates business rules.** | Flexible reasoning is insufficient for strict operational decisions. | [prior-auth-api](https://github.com/balasaikunapareddi/prior-auth-api) — Deterministic workflow validation. |
| **The protocol changes. The integration assumptions don't.** | Existing agent-tool interactions may behave differently. | [mcp-2-vs-1](https://github.com/balasaikunapareddi/mcp-2-vs-1) — Compare protocol behavior through implementation. |
| **The forecast knows the past but misses what's coming.** | Historical data alone misses important external events. | [context-aware-forecasting](https://github.com/balasaikunapareddi/context-aware-forecasting) — Context-aware forecasting. |

---

## Beyond the code

I write about AI capabilities, overlooked failure modes, and practical engineering solutions.

[Read on Medium →](https://medium.com/@balasaikunapareddi) · [Connect on LinkedIn →](https://www.linkedin.com/in/bala-sai/)

---

> **Don't just test whether AI can do the job.
> Test what happens when things go wrong.**

If these patterns help you build more dependable systems, [star the cookbook](https://github.com/balasaikunapareddi/ai-agent-cookbook) or [follow my work](https://github.com/balasaikunapareddi).
