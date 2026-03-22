# Business Simulation Modeling

Discrete-event simulation and waiting line modeling project using Excel-based stochastic models to analyze two real-world operations scenarios — bank teller queuing and port logistics. Covers the full workflow from distribution fitting and model building to sensitivity analysis, cost optimization, and executive reporting.

---

## Skills Demonstrated

- **Discrete-Event Simulation** — Designing and executing stochastic simulation models in Excel
- **Queuing Theory** — Waiting line modeling to analyze service efficiency and customer flow
- **Distribution Fitting** — Fitting random variable distributions to observed data for realistic simulation inputs
- **Sensitivity Analysis** — Testing model behavior across variable conditions to identify optimal configurations
- **Cost Optimization** — Evaluating operational trade-offs to minimize total daily cost
- **Executive Reporting** — Translating simulation results into clear, decision-ready business summaries

---

## Repository Contents

| File | Description |
|------|-------------|
| `models/bank_teller_waiting_line_model.xlsx` | Queuing simulation model for bank teller operations — models customer arrivals, service times, and wait times |
| `models/bank_teller_distribution_data.xlsx` | Random variable distribution fitting data used as inputs for the bank teller simulation |
| `models/port_simulation_model.xlsx` | Full discrete-event simulation model for port dock operations including cost and utilization analysis |
| `models/port_simulation_template.xlsx` | Base template used as the starting point for the port simulation |
| `reports/executive_summary.docx` | Executive summary of simulation findings with recommendations for operational decision-making |
| `reports/simulation_class_exercise.docx` | Class exercise writeup documenting simulation methodology and results |
| `visuals/avg_system_time.png` | Chart: average total time a unit spends in the system across simulation runs |
| `visuals/avg_wait_time.png` | Chart: average wait time before service begins |
| `visuals/dock_utilization.png` | Chart: dock utilization rates across scenarios |
| `visuals/total_daily_cost.png` | Chart: total daily cost comparison across operational configurations |

---

## Repository Structure

```text
business-simulation-modeling/
├── README.md
├── models/
│   ├── bank_teller_waiting_line_model.xlsx
│   ├── bank_teller_distribution_data.xlsx
│   ├── port_simulation_model.xlsx
│   └── port_simulation_template.xlsx
├── reports/
│   ├── executive_summary.docx
│   └── simulation_class_exercise.docx
└── visuals/
    ├── avg_system_time.png
    ├── avg_wait_time.png
    ├── dock_utilization.png
    └── total_daily_cost.png
```

---

## Simulation Scenarios

### Bank Teller Waiting Line
Models a multi-server queuing system for bank teller operations. Uses fitted probability distributions for customer interarrival times and service durations to simulate queue behavior, measure average wait times, and evaluate staffing configurations.

### Port Logistics Simulation
Discrete-event simulation of dock operations at a port facility. Analyzes ship arrival patterns, dock availability, service times, and associated costs to identify the configuration that minimizes total daily operating cost while maintaining acceptable utilization rates.

---

## Tools & Technologies

`Microsoft Excel` `Discrete-Event Simulation` `Queuing Theory` `Stochastic Modeling` `Sensitivity Analysis` `Microsoft Word`

---

## About This Repository

This repository is part of a broader data and analytics portfolio. The work here reflects applied skills in operations analytics and simulation directly relevant to roles in:

- Data Analysis
- Operations Analytics
- Business Intelligence Engineering
- Supply Chain & Logistics Analytics
- Business Analysis
