### What software did you use to create your data visualization?

I created the visualization in Jupyter Notebook using Python. I used pandas to import and filter the TTC subway delay dataset and Matplotlib to create and save the bar graph. Link to dataset: https://open.toronto.ca/dataset/ttc-subway-delay-data/

### Who is your intended audience?

The intended audience is anyone looking for a simple overview of how frequently delays were recorded on different TTC subway lines. This may include TTC riders, students, transportation researchers, and members of the public. I designed the graph so that it could be understood without a technical background.

### What information or message are you trying to convey with your visualization?

The visualization compares the number of recorded delays on the Yonge–University, Bloor–Danforth, and Sheppard lines. The Yonge–University line had the most recorded delays, followed by the Bloor–Danforth line, while the Sheppard line had substantially fewer.

The graph shows the number of delay records, not their duration or severity. It should therefore not be interpreted as showing which line provided the worst overall service.

### What aspects of design did you consider when making your visualization?

I chose a bar graph because it clearly compares counts across a small number of categories. The subway lines appear on the x-axis, while the number of recorded delays appears on the y-axis.

I used a descriptive title and clear axis labels so that the graph could be understood without referring to the code. I also added the exact count above each bar, allowing readers to see both the overall pattern and the specific values. The y-axis begins at zero to avoid exaggerating differences between the lines. Consistent bar widths and spacing ensure that no category receives unnecessary visual emphasis.

### How did you ensure that your data visualization is reproducible?

I created the visualization entirely through Python code rather than manually editing the graph. The code imports the original CSV file, filters the “Line” column, counts the records for each selected subway line, and generates the graph. Someone using the same dataset and required Python libraries should be able to rerun the code and produce the same result.

I saved the graph directly using `plt.savefig()` instead of taking a screenshot. For reproducibility, the dataset, code, software requirements, and file structure should be stored together. The results could change if the dataset is updated, cleaned differently, or moved to another file path, so recording the dataset’s date or version would also be helpful.

### How did you ensure that your data visualization is accessible?

I used a familiar chart type, clear labels, and a descriptive title. The graph does not rely only on colour because each bar is identified by a text label. I also included the numerical value above each bar so that readers can access the exact counts directly.

I chose readable font sizes and figure dimensions and saved the image at 300 DPI for clarity. The graph could also be accompanied by alternative text, something like this: “A bar graph shows 4,988 delay records on the Yonge–University line, 4,145 on the Bloor–Danforth line, and 342 on the Sheppard line.”

### Who might be impacted by your visualization?

TTC riders may be affected because the graph could shape their perceptions of the reliability of different subway lines. Communities that depend heavily on a particular line may interpret a high delay count as evidence that their transportation needs are not being met. TTC employees, transportation planners, municipal decision-makers, accessibility advocates, and researchers could also be affected if the graph is used in discussions about transit performance or funding.

However, the graph could be misleading without context. The Yonge–University and Bloor–Danforth lines are longer and serve more stations and passengers than the Sheppard line. A higher raw delay count does not necessarily mean that an individual rider is more likely to experience a delay. The graph should therefore be presented as a comparison of recorded counts, not a complete measure of reliability.

### How did you choose which dataset features to include or exclude?

I included the “Line” variable because the purpose was to compare delay counts across three subway lines. I counted records labelled “YU,” “BD,” or “SHP.”

I excluded variables such as date, time, station, delay code, delay duration, and gap duration because they were not needed to answer this question and would have made the graph less focused. I also excluded mixed labels such as “YU/BD” because they could not be assigned to one line without making an additional assumption. This choice should be documented because it may slightly affect the totals.

The visualization also does not account for differences in line length, ridership, operating frequency, or observation period. These factors would be important for a more detailed comparison, such as delays per passenger, station, or service hour.

### What 'underwater labour' contributed to your final visualization?

Although the final graph appears simple, it required several less-visible tasks. These included finding and downloading the dataset, understanding the columns and line codes, checking for missing or inconsistent values, deciding how to handle mixed labels, and confirming that each row represented a delay record.

I also wrote and debugged the Python code, selected the chart type, revised the title and labels, added value labels, adjusted the figure size, created the output directory, and troubleshot the image-saving process. Finally, I had to decide what conclusions the data supported and what limitations should be explained. This work is not visible in the final graph, but it directly affects its accuracy, clarity, and ethical interpretation.