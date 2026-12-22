# AegisAI: IT Service Health Monitoring on ServiceNow

AegisAI is a rule-based IT service health monitoring application built as a scoped app on ServiceNow. It calculates service health scores, detects problem patterns, and automatically generates insights, recommended actions and analysis, all shown on one dashboard.

> **Note:** AegisAI uses rule-based logic and predefined recommendations. It is not a trained machine learning model.

## Problem

IT teams often find out about service problems late, and then investigate and respond manually. Signals such as rising incident counts or slow resolution times are easy to miss.

## Solution

AegisAI watches each IT service, scores its health, and detects patterns early. It then creates insights, suggested actions and a short impact and risk analysis automatically, so teams can act sooner.

## Features

- **Health classification thresholds:** Healthy (80–100), Warning (50–79), Critical (below 50)
- **Service health history** recorded on every change
- **5 pattern detections:** Incident Spike, Recurring Issue, High Resolution Time, Unusual Activity, Health Degradation
- **3 automated flows** that create Insights, Recommended Actions and Advanced Analysis
- **Auto-filled timestamps** on new Insights
- **Interactive dashboard** displaying Healthy, Warning, Critical and Total Services, AegisAI Insights and Recommended Actions

## How it works

```
IT Service updated
      ↓
Health score calculated (Business Rule)
      ↓
Service Health record created (Business Rule)
      ↓
Pattern detected (Business Rules + Script Include)
      ↓
Insight created (Flow)
      ↓
Recommended Action created (Flow)   +   Analysis created (Flow)
      ↓
Dashboard
```

## Data model

| Table | Purpose |
|---|---|
| IT Services | The services being monitored |
| Service Health | Health history for each service |
| Detected Patterns | Patterns found by the detection rules |
| AegisAI Insights | Plain-language insights from each pattern |
| Recommended Actions | Suggested next steps |
| AegisAI Analysis | Root cause, impact and risk analysis |

## Screenshots

### Dashboard
![Dashboard top](01a-dashboard-top.png)
![Dashboard bottom](01b-dashboard-bottom.png)

### Data model
![Data model](02-data-model.png)

### Business rules
![Business rules](03-business-rules.png)

### Flows
![Flows](04-flows.png)

### Flow execution
![Flow execution](05-flow-execution.png)

### Analysis record
![Analysis record](06-analysis-record.png)

### Recommended actions
![Recommended actions](07-recommended-actions.png)

## Tech used

- ServiceNow scoped application
- Business Rules (health scoring and pattern detection)
- Script Include (`AegisAIPatternUtils`) for reusable server-side pattern detection logic
- Flow Designer
- UI Builder (dashboard)

## Testing

- Edited an IT Service (Incident Count and Average Resolution Time) and confirmed the full chain: Service Health, Detected Pattern, Insight, Recommended Action and Analysis.
- Verified all five pattern branches fill Impact Analysis and Risk Prediction.
- Found and fixed a bug where Insights stored a choice label instead of the stored value, by checking the pattern type on the linked Detected Pattern.

## Limitations

- Detection uses fixed rules and thresholds.
- Recommendations and analysis text are predefined per pattern type.
- Tested with sample data on a developer instance.

## Future improvements

- Due dates and notifications for critical patterns
- Mark Insights resolved when actions are completed
- Donut chart on the dashboard
- Use real incident data and machine learning for detection


## Author
Anoohya Sreeramdas 
