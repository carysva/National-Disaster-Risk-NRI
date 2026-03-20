# Natural Disaster Risk Index (NRI) Analytics

## About
Natural disaster risk analytics translating FEMA National Risk Index and socioeconomic indicators into decision-ready insights for resource allocation under uncertainty.

## Business Objective
Organizations managing geographically distributed operations must allocate limited resources under uncertainty. This project addressed:
- How expected losses differ across socially vulnerable communities
- How accurately regional risk can be predicted using socioeconomic indicators

## Data & Features
- FEMA National Risk Index (including SOVI and Expected Annual Loss)
- U.S. Census / ACS socioeconomic indicators at the county level

## Analytical Approach
- Integrated FEMA NRI loss/risk metrics with socioeconomic vulnerability variables
- Explored loss distribution behavior (skew / non-normal patterns)
- Applied statistically appropriate testing (including non-parametric methods such as Kruskal-Wallis)
- Modeled expected annual loss using machine learning approaches including:
  - Random Forest
  - K-Nearest Neighbors (KNN)

## Key Findings (from the project narrative)
- Counties with higher social vulnerability have consistently experienced larger hurricane losses
- Population loss shows the most significant variation across vulnerability levels
- Random Forest produced extremely accurate predictions for key Florida counties (near 0% error reported in the narrative)

## Strategic Recommendations (decision-ready outputs)
- Allocate **$25M-$40M over 5 years** to top at-risk counties (projected return and loss-prevention benefits stated in the narrative)
- Establish a **$5M Predictive Analytics Operations Center** in the Florida Division of Emergency Management
- Launch a **$50M Workforce and Housing Stability** initiative in highest-risk counties (1% improvement impact stated in the narrative)

## Included Files
- `NRI Project (1).pdf` (project deck + analysis narrative)

## Portfolio Notes
This is a BA/analytics portfolio piece focused on translating complex risk signals into actionable strategy, not just producing a model.

