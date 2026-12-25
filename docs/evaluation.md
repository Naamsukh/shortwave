# Evaluation

Views alone do not decide anything. A channel wins on attention kept and audience gained per dollar.

## What we track

| Metric | Source |
|---|---|
| Videos produced, time per video, cost per video | Pipeline log |
| Views, engaged views | Analytics API |
| Average view duration and percentage viewed | Analytics API |
| Retention curve | Analytics API, one video per query |
| Subscribers gained | Analytics API |
| Likes, comments, shares | Analytics API |
| Revenue | Analytics API, only once in the Partner Programme |
| Viewed vs swiped away | YouTube Studio, entered by hand weekly |

## How channels are compared

Four numbers per channel, in this order:

1. **Percentage viewed.** Did people stay?
2. **Viewed vs swiped away.** Did the hook work?
3. **Subscribers per 1,000 engaged views.** Did they want more?
4. **Cost per 1,000 engaged views.** What did it cost?

## Rules

- No verdict before 20 Shorts per channel. This number is a judgement call, not a statistical result.
- Same posting rhythm on every channel, so timing does not skew the comparison.
- Compare medians, not averages. One viral video should not decide the result.
- Review every two weeks. Stop a channel that is last on numbers 1-3 after 20 Shorts.
- All metrics sit in one SQLite table, one row per video per day.
