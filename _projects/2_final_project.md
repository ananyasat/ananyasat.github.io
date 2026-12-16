
---
name: "Behind Urbana's Rental Doors: What Housing Inspections Reveal"
layout: page
published: true
tools: [Python, Pandas, Altair, HTML, vega-lite]
description: An interactive exploration of rental inspections in Urbana.
permalink: /projects/final-project/
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---
# Behind Urbana's Rental Doors: What Housing Inspections Reveal

**By Ananya Satheesh**

## Why Rental Inspections Matter

For many students and residents in Urbana, Illinois, renting a home is an important part of everyday life. However, finding a rental property involves more than comparing prices and locations. The condition of a property is also important. Rental inspections provide another source of information that residents can use to learn more about housing in their community. Using publicly available inspection records from the City of Urbana, this project explores how recorded inspection counts and grades vary across years and locations.

## Exploring Rental Inspections Over Time

The visualization below allows readers to explore the relationship between inspection years and inspection grades. In the available sample, 2025 has the highest number of inspection records, with nine, followed by 2026 with five. However, the number of records alone does not tell us how properties were graded. By selecting a year, readers can explore the distribution of grades associated with that year.

*Click on a year in the left chart to explore its inspection grade distribution in the right chart. Double-click to reset the selection.*

<vegachart schema-url="{{ site.baseurl }}/assets/rental_inspections.json" style="width: 100%"></vegachart>

*Source: City of Urbana Rental Inspection Grades History. Visualization created by Ananya Satheesh.*

## Looking Beyond Inspection Counts

While the previous visualization shows the number of inspection records, comparing counts can be misleading when different years contain different numbers of observations. The following chart instead shows the percentage of records belonging to each inspection grade within each year.

For example, all four records from 2022 are classified as Class B, while the five records from 2026 include 40% Class A and 60% Class B. A stacked percentage bar chart makes these proportions easier to compare. Blue and orange are used to distinguish the two categorical inspection grades.

*Click an inspection grade in the legend to highlight it across years. Hover over the bars to view the corresponding record counts.*

<vegachart schema-url="{{ site.baseurl }}/assets/grade_distribution.json" style="width: 100%"></vegachart>

*Source: City of Urbana Rental Inspection Grades History. Visualization created by Ananya Satheesh.*

## Where Are These Rental Properties Located?

Inspection grades can also be explored geographically. The scatterplot below uses latitude and longitude to display the locations associated with inspection records. Each point represents an inspection record, and its color indicates the recorded grade.

Most locations in the sample appear close together, while two points appear farther northeast. This visualization provides a spatial perspective that cannot be seen in the previous bar charts. However, these clusters may reflect how the sample was collected rather than the actual distribution of rental properties throughout Urbana.

*Click a grade in the legend to highlight its locations. Hover over individual points to view property addresses, inspection years, and grades.*

<vegachart schema-url="{{ site.baseurl }}/assets/rental_locations.json" style="width: 100%"></vegachart>

*Source: City of Urbana Rental Inspection Grades History. Visualization created by Ananya Satheesh.*

## Why Is This Important to Urbana Residents?

To understand the broader importance of rental housing, this project also incorporates housing data from the U.S. Census Bureau. According to the 2020–2024 American Community Survey estimates, approximately 62.7% of occupied housing units in Urbana are renter-occupied, compared with 37.3% that are owner-occupied.

This provides additional context for understanding why rental property information matters in Urbana. With renters occupying more than half of the city's occupied housing units, access to inspection information can be valuable to a large portion of the community.

*Hover over each bar to see the housing percentage. Click a housing category in the legend to highlight it.*

<vegachart schema-url="{{ site.baseurl }}/assets/housing_tenure.json" style="width: 100%"></vegachart>

*Source: U.S. Census Bureau, QuickFacts, 2020–2024 American Community Survey. Visualization created by Ananya Satheesh.*

## Conclusion

Together, these visualizations offer different ways to explore rental housing information in Urbana. Inspection counts provide an overview of the available records, grade percentages allow comparisons across years, and geographic coordinates reveal spatial patterns within the sample. Census data provides broader context by showing the importance of rental housing to the community.

This analysis uses a preview sample of 24 rental inspection records rather than the complete city dataset. Therefore, the inspection visualizations should be interpreted as an exploration of the available sample, not as evidence of citywide trends or changes in housing quality. A future analysis using the complete dataset could provide a more comprehensive understanding of rental inspections in Urbana.

## Data Sources

1. City of Urbana. [Rental Inspection Grades History](https://data.illinois.gov/Local-Government/City-of-Urbana-Rental-Inspection-Grades-History/jnbr-y3e3). Illinois Open Data Portal.

2. U.S. Census Bureau. [QuickFacts: Urbana city, Illinois](https://www.census.gov/quickfacts/urbanacityillinois). American Community Survey, 2020–2024.

All four visualizations were created using Python, Pandas, and Altair.

<div class="left">
{% include elements/button.html link="https://github.com/ananyasat/ananyasat.github.io/blob/main/assets/urbana_preview_sample%20%281%29.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/ananyasat/ananyasat.github.io/blob/main/python_notebooks/final_project.ipynb" text="The Analysis" %}
</div>
