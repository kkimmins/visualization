### What software did you use to create your data visualization?

I created the visualization in Microsoft Excel. I imported and organized the TTC subway delay data, calculated the number of delay records for each month and year, and created a clustered column chart. I also used Excel’s formatting tools to add a title, legend, gridlines, and numerical labels above each bar. Link to dataset: https://open.toronto.ca/dataset/ttc-subway-delay-data/

### Who is your intended audience?

The intended audience is anyone interested in a simple overview of how recorded TTC subway delays changed between 2025 and 2026. This may include TTC riders, students, transportation researchers, transit planners, and members of the public. I designed the graph so that it could be understood without a technical or statistical background.

### What information or message are you trying to convey with your visualization?

The visualization compares monthly TTC subway delay records from January to April in 2025 and 2026. The main pattern is that recorded delays were much higher in 2026 during January, February, and March, but decreased substantially over the four-month period. The 2026 total fell from 8,483 delays in January to 1,554 in April. In contrast, the 2025 totals remained relatively stable at approximately 2,000 delays per month. By April, the 2026 total was lower than the 2025 total.

The graph shows the number of recorded delay events, not their duration, severity, cause, or effect on passengers. It should therefore not be treated as a complete measure of TTC service quality.

### What aspects of design did you consider when making your visualization?

I chose a clustered column chart because it allows two values to be compared within several categories. The months appear on the x-axis, and the number of recorded delays appears on the y-axis. The bars for 2025 and 2026 are positioned beside each other, making direct monthly comparisons easier.

I used a consistent colour for each year and included a legend to identify the two series. Numerical labels above the bars show the exact totals, while horizontal gridlines help readers estimate and compare values. The y-axis begins at zero to avoid exaggerating the differences. I also avoided three-dimensional effects and unnecessary decoration.

The title “Number of Delays” could be improved because it is fairly general. A clearer title would be “Monthly Number of TTC Subway Delays, January–April 2025 and 2026.” Adding a y-axis label such as “Number of recorded delays” would also make the measurement more precise.

### How did you ensure that your data visualization is reproducible?

I created the visualization from data and calculations stored in the Excel workbook. The source data, formulas, summary table, and chart can be kept together so that another person can inspect the calculations and recreate the graph. When the chart is linked to the summary table, it can also update when the underlying values change.

To improve reproducibility, I would preserve the original dataset, document any cleaning or filtering decisions, retain the formulas used to calculate the monthly totals, and record the dataset’s date or version. I would also avoid manually entering totals into the chart or changing individual bars.

Excel is less reproducible than a fully scripted tool such as Python because actions like filtering, copying, and formatting may be performed manually and not fully documented. Keeping the workbook organized and recording each processing step helps reduce this limitation.

### How did you ensure that your data visualization is accessible?

I used a familiar chart type, a simple layout, readable text, and numerical labels above each bar. Readers can therefore interpret the data from both the bar heights and the printed values. Month labels and a legend also help identify the categories and years.

The graph still relies partly on colour to distinguish between 2025 and 2026. Accessibility could be improved by using colour-blind-safe colours, adding different patterns or outlines to the bars, increasing the font size, and checking that the graph remains understandable in grayscale.

The graph could also include alternative text, such as: “A clustered column chart compares TTC subway delay records from January to April in 2025 and 2026. The 2025 totals remain near 2,000 per month, while the 2026 totals decrease from 8,483 in January to 1,554 in April. The 2026 total is higher from January through March but lower in April.”

### Who might be impacted by your visualization?

TTC riders may be affected because the graph could shape their perceptions of changes in subway reliability. Communities that rely heavily on public transit may use the information to discuss service quality, accessibility, or the need for investment. TTC employees, planners, municipal decision-makers, accessibility advocates, researchers, and journalists could also use the graph when discussing maintenance, staffing, scheduling, or resource allocation.

However, the differences between the two years could be misleading without additional context. Changes in reporting practices, service frequency, data completeness, or the definition of a delay may have affected the totals. The graph identifies a pattern in recorded delays, but it does not explain why that pattern occurred or which communities were most affected.

### How did you choose which dataset features to include or exclude?

I included the month, year, and total number of recorded delays because they were necessary for comparing monthly delay counts in 2025 and 2026. I used January through April because these were the months available or directly comparable for both years.

I excluded variables such as subway line, station, time of day, delay code, cause, delay duration, and gap duration because they were not required for this comparison. Including them would have made the graph more complicated and less focused.

However, excluding these variables limits the conclusions that can be drawn. The graph shows when delays were recorded but not where they occurred, what caused them, how long they lasted, or how many passengers were affected. It also uses raw totals. If service levels or ridership differed between the years, a measure such as delays per train trip, service hour, or passenger could provide a more meaningful comparison.

### What 'underwater labour' contributed to your final visualization?

Although the graph appears simple, it required several less-visible tasks. These included locating and importing the dataset, understanding the columns, checking the date format, separating records by month and year, and confirming that each row represented a delay record. I also checked for missing values, duplicates, inconsistent dates, and other data-quality issues.

Additional work included creating and checking the Excel formulas, calculating monthly totals, confirming that the chart referenced the correct cells, selecting the chart type, revising the labels, adding numerical values, and formatting the legend and gridlines. I also had to decide what conclusions the graph supported and what limitations should be explained. This work is not immediately visible, but it affects the visualization’s accuracy, clarity, reproducibility, and ethical interpretation.