# Customer Engagement Metrics Definitions

## Core Metrics

### Total Engagements
The total number of customer interactions across all channels in a given time period. This includes all types of engagements: email, phone, chat, in-person, and social media.

### Average Satisfaction Score
The mean satisfaction rating across all engagements where a satisfaction score was provided. Calculated by summing all satisfaction scores and dividing by the number of responses.

**Formula**: SUM(satisfaction_score) / COUNT(satisfaction_score)

### Resolution Rate
The percentage of engagements that were marked as "resolved" out of all engagements.

**Formula**: COUNT(resolved) / COUNT(all_engagements)

### Average Duration
The mean length of customer interactions in minutes. This helps understand how much time customers spend engaging with our service.

**Formula**: SUM(interaction_duration_minutes) / COUNT(engagements)

## Trend Analysis

### Quarter-over-Quarter Trends
When analyzing trends, we compare:
- Current quarter metrics vs. previous quarter
- Year-over-year comparisons for seasonal patterns
- Month-over-month for short-term trends

### Key Indicators
- **Increasing satisfaction**: Positive trend, indicates improving service quality
- **Decreasing resolution rate**: Negative trend, may indicate more complex issues
- **Increasing duration**: Could indicate more thorough service or more complex issues

## Data Interpretation Guidelines

1. **Satisfaction scores below 3.0**: Require immediate attention and follow-up
2. **Resolution rate below 85%**: Indicates potential service quality issues
3. **Sudden changes in metrics**: May indicate system issues or external factors
4. **Channel-specific trends**: Different channels may show different patterns

## Reporting Context

When reporting metrics, always include:
- Time period covered
- Total number of engagements
- Sample size for satisfaction scores (not all customers provide ratings)
- Any known data quality issues or anomalies

