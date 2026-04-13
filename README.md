# 🎯 Dooz Hindsight

[![CI](https://github.com/DoozHub/dooz-ecosystem/actions/workflows/dooz-hindsight-ci.yml/badge.svg)](https://github.com/DoozHub/dooz-ecosystem/actions/workflows/dooz-hindsight-ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

dooz-hindsight is a React + Vite web application for tracking decisions, predicted outcomes, and actual results over time. It provides a calibration dashboard that calculates a user's prediction accuracy, a decision timeline for recording choices with confidence levels, pattern detection across decision domains, and a lessons-learned repository. Data is managed client-side via Zustand stores.

---

> **The "I Told You So" System** — Decision Intelligence & Calibration

## Why Hindsight?

Every day we make decisions based on predictions:
- "This feature will take 2 weeks"
- "Customers will love this new design"
- "This hire will be a great culture fit"

But how often do we go back and check? **Almost never.**

Hindsight creates a feedback loop for decision-making, helping you:
- **Record decisions** with your predicted outcomes
- **Review outcomes** at 30/60/90 day intervals
- **Calculate calibration** — are you overconfident or underconfident?
- **Identify patterns** — where do you consistently miss?
- **Learn continuously** — improve future predictions

## Calibration Score

Your calibration score ranges from **-1 to +1**:

| Score | Meaning |
|-------|---------|
| -1.0 | Extremely pessimistic (reality better than predicted) |
| -0.5 | Moderately pessimistic |
| 0.0 | Perfectly calibrated |
| +0.5 | Moderately optimistic (reality worse than predicted) |
| +1.0 | Extremely optimistic |

## Example Output

```
📊 Calibration Report for Q4 2024
═══════════════════════════════════════

Decisions reviewed: 47
Average calibration: -0.23 (slightly pessimistic)

Patterns detected:
  📈 Technical estimates: overconfident (+0.31)
  📉 Market predictions: underconfident (-0.45)
  ✅ Timeline estimates: accurate (+0.08)

Recommendations:
  • Add 30% buffer to technical complexity estimates
  • Trust your market instincts more — you're too cautious
  • Your timeline estimates are solid, keep it up!
```

## Key Features

### 1. Decision Recording
Capture the full context of decisions:
- **What** — The decision itself
- **Why** — Reasoning and context
- **Alternatives** — What you didn't choose
- **Prediction** — Expected outcome with confidence level

### 2. Scheduled Reviews
Automatic prompts to review decisions:
- 30-day check-in: Early signal detection
- 60-day review: Mid-term assessment
- 90-day analysis: Full outcome evaluation

### 3. Pattern Detection
AI-powered analysis identifies:
- Overconfidence in specific domains
- Systematic biases
- Blind spots in decision-making
- Improving or declining accuracy

### 4. Organizational Learning
Aggregate insights across teams:
- Which decision types need more deliberation?
- Where should you trust your gut?
- What external factors consistently surprise you?

## Getting Started

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## Tech Stack

- **React 18** with TypeScript
- **Zustand** for state management
- **Recharts** for visualization
- **Vite** for build tooling
- **DoozieSoft Design System**

## The Philosophy

> "The best time to plant a tree was 20 years ago. The second best time is now."

The best time to start tracking your decisions was years ago. The second best time? **Right now.**

Hindsight helps you build a decision-making journal that compounds in value over time. Every recorded decision is an investment in your future judgment.

---

*Part of the Dooz AI Ecosystem*
