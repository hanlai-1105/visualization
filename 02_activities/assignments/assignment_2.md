# Data Visualization

## Assignment 2: Good and Bad Data Visualization

### Requirements:

- Data visualizations are important tools for communication and convincing; we need to be able to evaluate the ways that data are presented in visual form to be critical consumers of information 
- To test your evaluation skills, locate two public data visualizations online, one good and one bad  
    - You can find data visualizations at https://public.tableau.com/app/discover or https://datavizproject.com/, or anywhere else you like! 
- For each visualization (good and bad):  
    - Explain (with reference to material covered up to date, along with readings and other scholarly sources, as needed) why you classified that visualization the way you did.
      ```
     The poor visualization I selected is a dashboard panel for the “Appliances” subcategory in https://public.tableau.com/app/profile/pradeepkumar.g/viz/SuperstoreDashboard-VizExtensionsEdition/viz. I also added in my assignment-2 branch. It shows KPI totals (sales, profit, orders, customers) plus a small sparkline, and a large time-series chart from Jan 2024–Oct 2025. In the main chart, one thick blue line is emphasized while many pale gray lines form a dense “spaghetti” background. This is a weak visualization because the heavy overplotting creates clutter and makes the highlighted trend hard to read (turning points and relative changes get visually masked). It also lacks clear quantitative scaffolding on the main plot (e.g., a labeled y-axis/units), so viewers can’t interpret magnitude or compare months precisely. Finally, the decorative background adds substantial non-data ink that competes with the signal without providing interpretable context. In contrast, the KPI card is clear and informative.

     The good visualization I selected is a figure of six small “clock” charts (polar bar charts) summarizing message activity by time of day for different chats: Girlfriend, Best Buddy, Boys Group, Family Group, Fantasy Football Group, and Job Group. This figure is from https://datavizproject.com/data-type/polar-area-chart/, and I also added in Assigment-2 branch. Each circle is divided into time slices around a 24-hour clock (labels like 12 AM, 3 AM, 6 AM, etc.). Bars extend outward from the center; longer bars indicate more messages, and darker color highlights peak periods. I think it is good because the circular layout matches the cyclical nature of daily time, and small multiples make it easy to compare overall patterns across groups (e.g., evening-heavy vs midday-heavy chats). However, it is weaker for precise comparison because polar lengths are harder to judge than aligned bars, and there is no clear numeric scale.


      ```
    - How could this data visualization have been improved?  
      ```
      This dashboard (bad visualization example) could be improved by reducing clutter and restoring interpretability. First, replace the dense gray “spaghetti” lines with a clearer benchmark, such as a single comparison category, a median line, or a shaded band showing the interquartile range of other categories. If many categories must be shown, use small multiples or an interactive filter instead of plotting everything at once. Second, add quantitative scaffolding: a labeled y-axis with units (e.g., sales in dollars or rank), consistent tick marks, and light gridlines to support accurate reading. Third, simplify styling by removing decorative background elements and using subtle, purposeful highlighting.

      To improve this visualization (good visualization example), add a clear quantitative scale so viewers can interpret magnitude, not just peaks (e.g., radial tick labels or a shared maximum value across all charts). Use consistent binning and explicitly state the interval (hourly, 30-minute, etc.). Consider adding a small table or subtitle with total messages per chat to contextualize differences in volume. Reduce background texture and lighten gridlines to improve contrast and readability. If precise comparison is a goal, provide an alternative view (or a toggle) using aligned histograms/heatmaps, which make mid-level differences easier to judge than polar bars.
      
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
* Submission Due Date: `23:59 - 10/26/2025`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (assignment_2.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
