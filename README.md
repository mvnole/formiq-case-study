# FormIQ
**Football analytics · Forecast evaluation · Mobile web**

A match forecast is easy to display. The harder question is whether it would have been useful before kick-off. I built FormIQ with AI assistance to compare estimates with match results and see where a model gets things wrong.

![FormIQ dashboard with a fixture list, forecast and match detail panel](dashboard.jpg)

*Archived interface, 23 December 2026. All kick-off times are shown in Romanian local time.*

## One fixture, three checks

1. **Identity.** Team names vary across feeds. The app maps aliases before combining schedules, results and team context. A name match alone can still attach news to the wrong squad.
2. **Forecast.** The model combines team strength and goal distributions to estimate scorelines, 1X2 outcomes and goal totals. Market prices provide a separate benchmark.
3. **Evaluation.** The dashboard compares forecasts with past results. An apparent edge over the market is a hypothesis to test.

## What the tests showed

In the version 9 historical comparison, the model's average estimate for 1,022 selections was **43.3%**. The market estimate averaged **31.4%**. The observed hit rate was **29.4%**. The simulated return was **−14.1%**. This subset was selected for disagreement with the market, so it cannot establish accuracy across all matches.

That gap is why I treat a large disagreement as a reason to check data coverage, team identity and calibration before interpreting the result.

## Implementation

**React · TypeScript · JavaScript · Node.js · SQL**  
Fixture ingestion, source reconciliation, statistical models, historical testing and a responsive Romanian-language interface.

The application and its source repository are private. This case study includes an archived view and a summary of one test run.
