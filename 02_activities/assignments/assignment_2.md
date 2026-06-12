# Data Visualization

## Assignment 2: Good and Bad Data Visualization

### Requirements:

- Data visualizations are important tools for communication and convincing; we need to be able to evaluate the ways that data are presented in visual form to be critical consumers of information 
- To test your evaluation skills, locate two public data visualizations online, one good and one bad  
    - You can find data visualizations at https://public.tableau.com/app/discover or https://datavizproject.com/, or anywhere else you like! 
- For each visualization (good and bad):  
    - Explain (with reference to material covered up to date, along with readings and other scholarly sources, as needed) why you classified that visualization the way you did.
      ```
      GOOD VISUALIZATION (link: from https://vizzlo.com/gallery/stacked-bar-chart/example/fifa-world-cup-medal-table):
      I chose the FIFA World Cup medal table as a relatively good data visualization because it communicates its main message quickly. Using a horizontal stacked bar chart is appropriate because the data are categorical, with countries as categories and medal counts as quantitative values. The horizontal layout also makes the country labels easy to read, which is preferable to rotating text or crowding labels on a vertical axis. Using the course framework, the visualization performs well aesthetically, substantively, and perceptually. Aesthetically, it is clean, uncluttered, and uses a simple colour scheme. Substantively, the bars appear to use a consistent linear scale starting at zero, so the viewer can make reasonable comparisons between countries. Perceptually, the message is clear. These criteria map onto the our three evaluation questions: whether a visualization is pleasing to look at, accurately represents data, and communicates the intended message clearly.

      BAD VISUALIZATION (link: https://utoronto-my.sharepoint.com/:i:/g/personal/mdkenny_kim_mail_utoronto_ca/IQChmRC0WCA4Q6du4t4zzSO1Ac9RvdU5EVFnriqUo1nG1oM?e=yFvkWt, from https://datavizproject.com/data-type/stacked-bar-chart/#):
      I chose the commute visualization because its stylistic choices actively get in the way of reading the data. The underlying topic is actually quite simple, but forcing it into a "test tube" graphic makes it harder to parse than a standard bar chart. This is a good example of how design choices are never neutral; they actively shape interpretation, and in this case, they distort it. Substantively, stacking two opposite outcomes inside the same tube makes no sense. Stacking implies the values aggregate into a meaningful total, but a lengthened commute and a shortened commute are moving in opposite directions. A viewer could easily misinterpret the total tube height as the cumulative number of affected employees, completely missing the internal comparison between the two groups. Perceptually, it is just as frustrating. The y-axis is isolated on the far left, meaning you have to squint across the page to align the liquid levels inside individual tubes with the scale. Add in the rounded bottoms, decorative floating bubbles, thick outlines, and massive empty space, and you get a textbook case of "chartjunk." These elements might make the graphic eye-catching, but they lack precision and violate a core course lesson: data visualization should prioritize clarity and accuracy over just looking nice. Aesthetically, it is memorable, but the design is too loud. The bright yellow background competes with the data, and placing the legend so far from the tubes forces unnecessary work just to figure out what you are looking at.

      External sources:
      https://www.tandfonline.com/doi/abs/10.1080/01621459.1984.10478080
      https://data.europa.eu/apps/data-visualisation-guide/chart-junk-and-data-ink-origins
      https://ptgmedia.pearsoncmg.com/images/9780321934079/samplepages/9780321934079.pdf
      ```
    - How could this data visualization have been improved?  
      ```
      GOOD VISUALIZATION:
      The main drawback of using a stacked bar chart is that only the gold segments share a common baseline, which makes comparing the silver and bronze segments across different countries a bit cumbersome. To fix this, adding direct value labels right on the bars would save the viewer from constantly estimating counts against the x-axis. The metadata could also be tighter. The title should explicitly state the time period (e.g. up to the 2022 World Cup), the source needs to be more specific than just a vague "FIFA," and if the ranking is meant to prioritize gold medals over total counts, that logic should be spelled out clearly.

      BAD VISUALIZATION:
      This would be instantly improved by ditching the test tubes for a clean grouped or diverging bar chart. Giving each time category two distinct, geometric bars side-by-side would make comparisons effortless. Even better, a diverging bar chart could place shortened commutes below a zero baseline and lengthened commutes above it, visually reinforcing the opposite directions of the data. The graphic also needs to strip away the yellow background and add direct value labels, a clear title, and a proper data source. Clarifying exactly what the minute categories mean is also important. Switching to a clean, 2D layout would respect the principles of data ink and provenance, making the graphic look trustworthy rather than cartoonish.
      ```
- Word count should not exceed (as a maximum) 500 words for each visualization (i.e. 
300 words for your good example and 500 for your bad example)

### Why am I doing this assignment?:

- This assignment ensures active participation in the course, and assesses the learning outcomes
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story

### Rubric:

| Component               | Scoring   | Requirement                                                 |
|-------------------------|-----------|-------------------------------------------------------------|
| Data viz classification and justification | Complete/Incomplete | - Data viz are clearly classified as good or bad<br />- At least three reasons for each classification are provided<br />- Reasoning is supported by course content or scholarly sources |
| Suggested improvements  | Complete/Incomplete | - At least two suggestions for improvement<br />- Suggestions are supported by course content or scholarly sources |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 -  2026-06-09`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (assignment_2.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [x] Create a branch called `assignment-2`.
- [x] Ensure that the repository is public.
- [x] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [x] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
