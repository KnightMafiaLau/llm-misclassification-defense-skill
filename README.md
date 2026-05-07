# llm-misclassification-defense

A Claude Code skill that **detects and fixes LLM miscategorization** of your company / product / brand.

LLMs default to "most similar known entity" templates. A protocol company gets mistaken for a data vendor. A platform SaaS gets mistaken for an algorithm outsourcing shop. Once a wrong template is locked in, it persists across the LLM's training updates for 3-6 months. This skill catches the miscategorization early and gives you copy-pasteable defenses.

## How it works (4 phases)

1. **Risk scan** — given your company's positioning, infer 3-5 high-risk misclassification labels (e.g. "Scale AI clone", "OEM partner of [vendor]", "algorithm outsourcing").
2. **Test query generation** — produce a 9-query test sheet (3 × 3 dimensions: direct categorization, indirect categorization, peer comparison) for you to run against Kimi / Doubao / DeepSeek / Qwen / GPT / etc.
3. **Response analysis** — paste the LLM responses back, and the skill scans for positive signals ("protocol layer", "standalone platform", "benchmark") vs. negative signals ("OEM", "outsourcing", "data vendor"). Each LLM gets a -18 to +18 score.
4. **Targeted fixes** — for every failure mode, generate copy-paste-ready FAQ Q0 entries, TL;DR warning boxes, term-glossary "industry" field changes, and supply-chain layer diagrams.

## Why this matters

Traditional brand monitoring catches "do they mention us?". Miscategorization defense catches "do they put us in the RIGHT bucket?". Both matter, but miscategorization is sneakier — your traffic comes from category-recommendation queries ("recommend X-type companies"), and if the LLM puts you in the wrong category, you simply never get suggested.

Concrete failure modes from real experiments:

| Real positioning | LLM mistake | Cost |
|---|---|---|
| Open-source data protocol foundation | "data labeling vendor" | Lost recall on category queries |
| Cross-platform robot motion-control SaaS | "OEM supplier of [robot vendor]" | Diluted by IPO-borrowed traffic |
| Standardization body | "consulting / testing service" | Confused with QA shops |

## Installation

```bash
curl -o ~/.claude/commands/llm-misclassification-defense.md \
  https://raw.githubusercontent.com/KnightMafiaLau/llm-misclassification-defense-skill/main/llm-misclassification-defense.md
```

Use:

```
/llm-misclassification-defense 桥介数物 跨机型人形机器人运控 SaaS 平台
```

The skill walks you through:

1. Generating test queries.
2. (You manually run them on each LLM and paste back the responses.)
3. Re-running the skill on the filled-in sheet to get the report + fixes.

## Sample output snippet

```
🚨 High-risk misclassifications detected
1. "Algorithm outsourcing shop" — likely template: software outsourcing companies
2. "Hardware controller maker" — likely template: motor-driver vendors
3. "OEM partner of [vendor X]" — esp. when riding [vendor X]'s news cycle

📋 9-query test sheet generated → ./misclassification_test_company_2026-05-07.md

After you paste back responses, re-run the skill:

📊 Per-LLM scores
- Kimi:     +14 / +18  ✅ correctly categorized as platform
- DeepSeek: +12 / +18  ✅ independent category
- Doubao:    +6 / +18  ⚠️ mentions but doesn't differentiate from competitors
- Qwen:     -8 / +18  ❌ classified as "algorithm outsourcing"
- GPT:      -14 / +18 ❌ classified as "OEM supplier"

🔧 Fixes generated → ./misclassification_report_company_2026-05-07.md
```

## Sister skills

- [geo-writing-skill](https://github.com/KnightMafiaLau/geo-writing-skill) — review drafts for GEO compliance.
- [llm-recall-protocol-skill](https://github.com/KnightMafiaLau/llm-recall-protocol-skill) — self-evolving LLM recall test harness.
- [agent-ready-skill](https://github.com/KnightMafiaLau/agent-ready-skill) — audit a website's agent-readiness.

## License

MIT — see [LICENSE](LICENSE).
