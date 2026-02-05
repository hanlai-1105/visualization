# Data Visualization

## Assignment 3: Final Project

### Requirements:
- We will finish this class by giving you the chance to use what you have learned in a practical context, by creating data visualizations from raw data. 
- Choose a dataset of interest from the [City of Toronto’s Open Data Portal](https://www.toronto.ca/city-government/data-research-maps/open-data/) or [Ontario’s Open Data Catalogue](https://data.ontario.ca/). 
- Using Python and one other data visualization software (Excel or free alternative, Tableau Public, any other tool you prefer), create two distinct visualizations from your dataset of choice.  
> I used the data from https://data.ontario.ca/dataset/71244894-f3e1-4be0-a69a-9bdc4eb45ac1/resource/9d81dc27-32ef-4864-94b5-f09950d00c72/download/updated_sbpr_data_table_en_oct2025.xlsx
- For each visualization, describe and justify: 
    > What software did you use to create your data visualization?
    Excel (PivotTable + PivotChart)

    > Who is your intended audience? 
    School board improvement teams and administrators
    Education researchers / course audiences learning about system-level patterns
    Policy and planning staff who monitor indicators across boards

    > What information or message are you trying to convey with your visualization? 
    The scatter plot shows whether boards with higher Grade 6 EQAO reading results tend to also have higher 4-year graduation rates. The message is descriptive: it visualizes an association between early literacy performance and later graduation outcomes at the board level (not individual students).

    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 

    Chart type matched to the question: scatter plot supports “relationship between two continuous variables.”
    Trendline added for interpretability: a linear trendline summarizes the overall direction of the relationship.
    Clear labels and scale: axis titles specify the variables and that values are proportions/percentages.
    Avoid clutter: no labels on every point (too crowded); the overall pattern is emphasized.

    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
    
    I used a chart built directly from the data table (not copied values).And I used consistent steps: same columns, same chart type, same trendline setting. Finally, I saved the workbook as .xlsx so formulas/chart settings are preserved.
    If I had made the chart by manually editing values (non-reproducible workflow), it would be harder to: verify the calculations, update the chart when new data is added,and ensure consistent results across versions.
    
    > How did you ensure that your data visualization is accessible?  
    My visulization can be opened in multiple browses. In addition, I asked a few friends to read it, and received al positive feedback. Moreover, I used. the following ways to increase the accessiblity of my visualization:
    Used descriptive title and axis titles so the chart can be understood without extra explanation.
    Used high-contrast markers and readable font size.
    
    > Who are the individuals and communities who might be impacted by your visualization?  
    Students and families (because interpretations can influence priorities and supports).
    Educators and administrators (as comparisons may affect planning and evaluation).
    Communities served by boards with different resource contexts (visuals can shape narratives, so context matters).

    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 
    I included Grade 6 EQAO Reading Results (early literacy indicator) and 4-year Graduation Rate (later outcome indicator).
    I excluded other outcomes like OSSLT, credits, 5-year grad to keep the plot focused on one clear relationship Board characteristics (region/type) since the goal here is the overall association, not subgroup comparison.

    > What ‘underwater labour’ contributed to your final data visualization product?
    Checking the two columns are numeric and consistently scaled (percent vs proportion).
    Handling missing values (removing rows where either value is blank).
    Deciding on the comparison level (board-level association, not student-level causation).
    Formatting choices (axis labels, trendline, readable layout).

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
