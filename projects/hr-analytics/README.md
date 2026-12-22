# Workforce Intelligence & Employee Attrition

Independent Power BI project by Mahesh Choudhary.

## Problem statement
Employee departures can disrupt operations and increase recruitment costs. This independent project explores which workforce groups exhibit higher attrition and provides evidence to guide retention investigations.

## Analytical approach
- Reviewed 1,480 source rows and reconciled them against 1,470 unique employee IDs.
- Segmented departures by age, compensation, tenure, education, department and job role.
- Compared attrition counts with group-level attrition rates using unique employee IDs.
- Analyzed job satisfaction among employees who departed.

## Output
A Power BI workforce dashboard with department filters, six KPI cards and visualizations of employee departures across key HR segments. Supplementary rate calculations below use the deduplicated CSV.

## Findings
- 237 of 1,470 employees had an attrition record (16.1%).
- Sales Representatives had a 39.8% attrition rate (33 of 83); Laboratory Technicians had 23.9% (62 of 259).
- Employees aged 18–25 had the highest age-group rate (35.8%), while employees aged 26–35 had the largest departure count (116).
- The lowest salary group recorded 163 departures from 749 employees (21.8%).

## Recommendations
- Investigate the relatively high attrition rates in sales representative and laboratory technician roles.
- Review early-career onboarding and engagement practices.
- Assess compensation competitiveness, role conditions and satisfaction together.
- Track retention initiatives over time; do not infer causation from these descriptive patterns.

## Files
- [hr-dashboard.pbix](hr-dashboard.pbix)
- [hr-dataset.csv](hr-dataset.csv)
- [Workforce analytics dashboard](hr-overview.webp)

## Limitations
The supplied report’s gender visual applies a YearsAtCompany filter and shows 140 male and 79 female departures. The full deduplicated dataset has 150 male and 87 female departures. The dashboard is a static preview and the findings do not establish causation.
