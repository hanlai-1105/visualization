# Data Visualization

## Assignment 3: Final Project

### Requirements:
- We will finish this class by giving you the chance to use what you have learned in a practical context, by creating data visualizations from raw data. 
- Choose a dataset of interest from the [City of Toronto’s Open Data Portal](https://www.toronto.ca/city-government/data-research-maps/open-data/) or [Ontario’s Open Data Catalogue](https://data.ontario.ca/). 
- Using Python and one other data visualization software (Excel or free alternative, Tableau Public, any other tool you prefer), create two distinct visualizations from your dataset of choice.  
> I used dataset from https://www.toronto.ca/city-government/data-research-maps/open-data/ (ttc delay info)
- For each visualization, describe and justify: 
    > What software did you use to create your data visualization?
    Excel (PivotTable + PivotChart)

    > Who is your intended audience? 
    Riders and community stakeholders who want a clear view of when delays are worse.
    Transit service planners and operations staff who track reliability patterns

    > What information or message are you trying to convey with your visualization? 
    The line chart shows how total delay minutes change day-by-day across the time period in the dataset. The message is:
    Some days have much higher total delay minutes than others, indicating possible disruption events or periods of lower service reliability.
    This is intended to be a descriptive overview (what happened and when), not a causal explanation for why delays occurred.

    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 

    I chose to use a line chart makes daily changes and spikes easy to see.
    I summarized the raw incident records into daily totals (sum of delay minutes) so the trend is readable.
    Chart title states what is being measured; axes label Date and Total delay minutes.
    Kept the chart uncluttered (single series), used a reasonable time scale on the x-axis, and ensured the y-axis uses minutes so values are interpretable.

    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
    
    I used a PivotTable to compute daily totals (instead of manual calculations). Additionally, I built the chart directly from the PivotTable (PivotChart), so it updates automatically if the data changes. I Kept the steps explicit (import → pivot → chart), so someone else can repeat them with the same file.
    If I had made the chart by manually editing values (non-reproducible workflow), it would be harder to: verify the calculations, update the chart when new data is added,and ensure consistent results across versions.
    
    > How did you ensure that your data visualization is accessible?  
    My visulization can be opened in multiple browses. In addition, I asked a few friends to read it, and received al positive feedback. Moreover, I used. the following ways to increase the accessiblity of my visualization:
    Used plain, descriptive text in the title and axis labels.
    Chose a single line (no reliance on color to distinguish categories).
    Ensured the chart is legible by using clear date formatting and a readable chart size.
    
    > Who are the individuals and communities who might be impacted by your visualization?  
    Daily riders who experience delays and plan commutes around reliability.Communities along the LRT corridor affected by service disruptions and longer travel times.
    Transit staff and leadership, since the visualization can influence decisions about staffing, maintenance, or service adjustments.

    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 
    I included Date and Min Delay because they directly support a daily time-trend view of delay magnitude.
    I excluded fields like Station, Time, Code, or Vehicle because they add detail that is useful for diagnosing causes, but they are not necessary for answering the “when are delays worse?” question in a single trend line.

    > What ‘underwater labour’ contributed to your final data visualization product?
    Parsing Date into a real date type and ensuring Min Delay is numeric.
    Deciding how to treat zero delays and missing values consistently.
    Choosing aggregation rules (sum of delay minutes; daily totals; Top 10 filter).
    Checking for oddities (e.g., long station names, inconsistent spacing).

- This assignment is intentionally open-ended - you are free to create static or dynamic data visualizations, maps, or whatever form of data visualization you think best communicates your information to your audience of choice! 
- Total word count should not exceed **(as a maximum) 1000 words** 
 
### Why am I doing this assignment?:  
- This ongoing assignment ensures active participation in the course, and assesses the learning outcomes: 
* Create and customize data visualizations from start to finish in Python
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story  
- This would be a great project to include in your GitHub Portfolio – put in the effort to make it something worthy of showing prospective employers!

### Rubric:

| Component         | Scoring  | Requirement                                                                 |
|-------------------|----------|-----------------------------------------------------------------------------|
| Data Visualizations | Complete/Incomplete | - Data visualizations are distinct from each other<br>- Data visualizations are clearly identified<br>- Different sources/rationales (text with two images of data, if visualizations are labeled)<br>- High-quality visuals (high resolution and clear data)<br>- Data visualizations follow best practices of accessibility |
| Written Explanations | Complete/Incomplete | - All questions from assignment description are answered for each visualization<br>- Explanations are supported by course content or scholarly sources, where needed |
| Code              | Complete/Incomplete | - All code is included as an appendix with your final submissions<br>- Code is clearly commented and reproducible |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 11/02/2025`
* The branch name for your repo should be: `assignment-3`
* What to submit for this assignment:
    * A folder/directory containing:
        * This file (assignment_3.md)
        * Two data visualizations 
        * Two markdown files for each both visualizations with their written descriptions.
        * Link to your dataset of choice.
        * Complete and commented code as an appendix (for your visualization made with Python, and for the other, if relevant) 
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-3`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
