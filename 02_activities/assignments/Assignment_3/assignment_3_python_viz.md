# Data Visualization

## Assignment 3: Final Project

### Requirements:
- We will finish this class by giving you the chance to use what you have learned in a practical context, by creating data visualizations from raw data. 
- Choose a dataset of interest from the [City of Toronto’s Open Data Portal](https://www.toronto.ca/city-government/data-research-maps/open-data/) or [Ontario’s Open Data Catalogue](https://data.ontario.ca/). 
- Using Python and one other data visualization software (Excel or free alternative, Tableau Public, any other tool you prefer), create two distinct visualizations from your dataset of choice.  
- For each visualization, describe and justify: 
> I used the data from https://data.ontario.ca/dataset/71244894-f3e1-4be0-a69a-9bdc4eb45ac1/resource/9d81dc27-32ef-4864-94b5-f09950d00c72/download/updated_sbpr_data_table_en_oct2025.xlsx
    > What software did you use to create your data visualization?
    Python
    (pandas, matplotlib)

    > Who is your intended audience? 
    
    School board leaders and planning teams who monitor system-lvel outcomes.

    > What information or message are you trying to convey with your visualization? 
    
    The visualization communicates how average outcomes differ across Board Language groups (English, French, English/French) across several indicators (e.g., Grade 6 reading, OSSLT, graduation rates). The intent is descriptive comparison, not ranking “better/worse” boards, and not making causal claims.

    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 

    1. Used a grouped bar chart of group means to make “between-group differences” easy to compare.
    2. Kept all metrics on a common scale (proportions 0–1) so bars are visually comparable.
    3. Limited the plot to a small set of outcome variables that directly support the goal.
    4. Added error bars (95% CI) to show uncertainty around group means.
    5. Added hatching patterns so groups remain distinguishable in grayscale printing and for some visual impairments.

    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
    
    The plot is generated from the Excel file using a single, rerunnable script (no manual editing).
    Cleaning steps (e.g., column renaming, trimming whitespace, dropping missing values only for included metrics) are included in code.
    The dataset-to-figure pipeline is transparent: load → transform → compute means/CI → plot.
    If the tool were not reproducible:
    A non-reproducible workflow (e.g., manual Excel chart edits) would make it harder to (1) verify calculations, (2) regenerate the chart after data updates, and (3) audit decisions like missing-data handling.

    > How did you ensure that your data visualization is accessible?  
    My visulization can be opened in multiple browsers. In addition, I asked a few school teachers to read it, and received al positive feedback. Moreover, I used. the following ways to increase the accessiblity of my visualization.
    Descriptive title and axis labels that state what is being compared and the measurement scale.
    Hatching + legend to reduce reliance on color.
    Readable tick labels (rotation and spacing).

    > Who are the individuals and communities who might be impacted by your visualization?  

    Students and families served by boards in each language group.
    Francophone communities (where language, geography, and program mandates may shape outcomes).
    Educators and administrators whose work may be compared across groups.
    Because comparisons can shape resource allocation or public narratives, it’s important to frame results as context-dependent descriptive patterns.

    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 
     I included variables that directly support cross-group comparison (and are interpretable on the same scale), such as: Grade 6 EQAO Reading, Grade 10 OSSLT, 4-year and 5-year graduation rates.
    I excluded variables that don’t support the specific goal or add noise:
    Identifiers (e.g., board number), or location fields unless doing a geography-focused comparison, progress/change variables, metrics with substantial missingness if they create misleading comparisons.
    
    > What ‘underwater labour’ contributed to your final data visualization product?
    Cleaning and standardizing column names (including long headers and spacing issues).
    Deciding which metrics are comparable.
    Handling missing values consistently (dropping only where needed).
    Verifying scale/units (proportions vs. percentages).
    Choosing a design that supports accessibility (hatching, readable labels, uncertainty bars).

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
