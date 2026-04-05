# Industry Research Team Plugin for Claude Code

A 5-agent research team that produces **sell-side quality in-depth industry reports** directly in your terminal.

## What It Does

Give it an industry — it returns a structured research report with:
- Value chain mapping with bottleneck identification
- Global player landscape (US/EU/CN/JP/KR)
- Key industry metrics and supply-demand dynamics
- Investment thesis with earnings delta
- Full valuation chain (Revenue → OP → NI → EPS → TP)
- Bull/Base/Bear scenario analysis
- Peer comparison (4+ peers)
- Hidden catalyst identification
- Top stock picks with risk assessment

## Team Composition

| Agent | Model | Role |
|-------|-------|------|
| **Research Lead** | Opus | Coordinator — dispatches team, verifies output quality |
| **Background Researcher** | Sonnet | Industry context — value chain, players, cycle position |
| **Industry Tracker** | Sonnet | Live data — news, metrics, broker reports, consensus |
| **Investment Analyst** | Opus | Synthesis — structural changes, beneficiaries, valuation |
| **Report Designer** | Haiku | Formatting — professional report layout |

## How It Works

```
Phase 1 (Parallel):  Background Researcher + Industry Tracker
                              ↓
Phase 2 (Sequential): Investment Analyst synthesizes both
                              ↓
Phase 2.5 (If needed): Additional research loop
                              ↓
Phase 2.75:           Lead verifies numbers & completeness
                              ↓
Phase 3:              Report Designer formats final output
```

## Installation

### Option 1: From GitHub
```bash
# Add the plugin
/plugin install github:hahnsh0204-svg/industry-research-team
```

### Option 2: Local
```bash
# Clone and use locally
git clone https://github.com/hahnsh0204-svg/industry-research-team.git
claude --plugin-dir ./industry-research-team
```

## Usage

After installation, just ask Claude Code to research an industry:

```
반도체 산업 리서치해줘
```
```
Energy sector deep dive
```
```
AI infrastructure industry research
```

### Follow-Up Updates
```
반도체 팔로우업
```
```
Semiconductor follow-up
```

## Supported Industries

| Input | Sector ID |
|-------|-----------|
| Semiconductor, Memory, HBM, Foundry | `ai_semi` |
| Energy, Power, Nuclear, Battery | `energy` |
| Space, Defense, Shipbuilding | `defense` |
| Robot, Humanoid | `robot` |
| Biotech, Pharma | `bio` |
| Commodities, Copper, Uranium | `commodity` |
| Macro, Rates, FX | `macro` |

You can research **any industry** — these are just pre-configured templates. The team adapts to whatever industry you specify.

## Output Quality

Reports follow sell-side equity research standards:
- Quantitative valuation with full calculation chain
- 3-scenario analysis (Bull/Base/Bear) with probability weights
- Minimum 4-5 peer comparison
- Hidden catalysts (not just consensus events)
- Explicit exit conditions and risk quantification

## Requirements

- Claude Code CLI
- Models used: Opus (Lead, Analyst), Sonnet (Background, Tracker), Haiku (Designer)

## License

MIT
