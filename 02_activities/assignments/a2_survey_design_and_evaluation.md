# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s)
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used

# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `#1`

Describe the purpose of your survey:

The purpose of the survey is to identify the main reasons entry- and lower-level employees are leaving the company and what factors most impact their job satisfaction (e.g., pay, workload, management, growth opportunities, culture). The results will help HR and the company prioritize specific changes to improve retention, employee experience, and department-level support strategies.

Describe your target population, sampling frame, sampling units, and observational units:

Target population: All current entry- and lower-level employees at the company (e.g., interns, junior/associate roles, entry-level support, coordinators), across all departments and locations and if possible the employees who has left in the last 3-6 months.

Sampling frame:
Current employees: the HRIS employee roster of all active employees in the entry- and lower-level job bands
Recent leavers : HR exit records for employees who voluntarily left in the last 3–6 months in the entry- and lower-level job bands.

Sampling units: Individual employees listed in the sampling frame (each eligible employee is one sampling unit).

Observational units: Individual employees/respondents who complete the survey 

Sampling Strategy:
Use a stratified random sample to ensure representation across departments (since turnover varies by department). Within each department, randomly select employees proportionally (or slightly oversample small/high-turnover departments) to avoid missing important patterns. This strategy improves fairness, reduces sampling bias, and makes it easier to compare results across departments/locations.


Your 5-10 question survey:
```
Question 1 — Overall, how satisfied are you with your job?

Scale: 1 (Very Dissatisfied) → 5 (Very Satisfied)

Question 2 - How likely are you to look for a new job within the next 6 months? 

( Multiple Choice)

Very likely

Likely

Unsure

Unlikely

Very unlikely

Question 3 —  Which factors most influence your job satisfaction? (Select up to 3)
( Checkbox )

Pay/compensation

Workload or stress

Work-life balance

Relationship with manager

Team culture

Career growth opportunities

Training/onboarding

Recognition and feedback

Role clarity

Benefits

Other: ______

Question 4 — How supported do you feel by your direct manager?
Scale: 1 (Not supported at all) → 5 (Very supported)

Question 5 —  How manageable is your typical workload?

( Multiple Choice )
Very manageable

Manageable

Sometimes too heavy

Often too heavy

Question 6 — Do you believe you have opportunities for career growth at this company?

(Multiple Choice) 

Yes, definitely

Maybe

Not really

No

Unsure

Question 7 - What is the ONE change the company could make that would most improve your experience and make you more likely to stay?

Open-ended questions generate the strongest insights for HR.

```

## Part B - Survey Evaluation:

Identify and describe survey features:

1. Sample type: 
   - Probability sample, cross-sectional design with stratified probability sampling (stratified at the province/CMA level)
   This resulted in 27 strata in all.
   - Includes a “rejective sampling” + sub-sampling approach to manage the high prevalence of non-volunteers (volunteers get the long interview; non-volunteers are split into long vs short interview groups).

2. Sample size: A field sample of approximatively 50,000 units was used. Among them, about 40,000 invitation letters to the electronic questionnaire were sent to selected households across Canada.

3. Target Population: All persons 15 years of age and older living in the ten provinces of Canada. It excludes full-time (residing for more than six months) residents of institutions.

4. Sampling frame: A frame that combines landline and cellular telephone numbers from the Census and various administrative sources with Statistics Canada's dwelling frame. Records on the frame are groups of one or several telephone numbers associated with the same address (or single telephone number in the case a link between a telephone number and an address could not be established). This sampling frame is used to obtain a better coverage of households with a telephone number.

5. Survey mode(s) : Mixed-mode:

  - CATI (computer-assisted telephone interviewing)
  - Self-completed electronic questionnaire (online)
  The respondents has the choice between French and English. The average time to complete the survey is estimated at 44 minutes.

6. Timeline:  2018-09-04 to 2018-12-28
7. Response rate: 41.9%
8. Weights:

Person-level weight on microdata file: WGHT_PER (basic person weight).
Bootstrap weights are also provided for design-based variance estimation (bootstrap used for sampling variability).
Weight adjustments include:

- adjustments related to the “rejective sampling” approach for some non-volunteers

- adjustments to match independent population totals (age-sex groups by province)


9. Data processing

- Processing used the SSPE generalized processing steps environment.
- Automatic + manual edits at macro/micro levels (family/consistency/flow edits). 
- In-interview checks: CATI had valid ranges, built-in edits, and enforced questionnaire flow, allowing many issues to be resolved during the interview

10. Cleaning, imputation, etc

- Donor imputation (nearest-neighbour style via a score function) is the main method; mean imputation used when donor imputation can’t be used.
- Imputation in nine steps (including formal/informal volunteering variables, donation file variables, solicitation methods).
- Income in 2018: personal income questions were not asked; instead, income was obtained via linkage to tax data (T1/T1FF/T4) for those who did not object; missing income was imputed.
11. Sources of error

StatsCan explicitly notes both sampling and non-sampling error.
Key non-sampling error sources highlighted:
- Coverage error: households without telephones (or not covered by the frame) are excluded from the surveyed population; results may be biased if excluded households differ.
- Non-response: non-response at both household and individual stages; weights are adjusted for non-response; additional modelling used administrative characteristics (e.g., income/household composition) to adjust nonresponse in 2018.
- Response/processing errors are acknowledged generally; QA included time-trend checks, cross-tabs, and comparisons with other sources.

12. Limitations, known biases, etc
- Telephone-frame coverage limitations (e.g., households without phones) may introduce bias, though StatsCan notes exclusions are “small” and thus expected biases are generally small.
- Mixed-mode (phone + online) can create mode effects in general survey practice (answers can differ by mode); StatsCan discusses mode effects in methodological materials (not specific estimates for GVP, but relevant as a limitation to mention carefully).
- The 2018 cycle includes questionnaire updates and a transition to online reporting, which can affect comparability to prior cycles depending on the measure.

13. Link to documentation and any additional sources used

https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234
https://www150.statcan.gc.ca/n1/en/catalogue/45250011
https://www150.statcan.gc.ca/n1/en/catalogue/452500112021001
https://www150.statcan.gc.ca/n1/daily-quotidien/210126/dq210126h-eng.htm
https://www150.statcan.gc.ca/n1/pub/89f0115x/89f0115x2019001-eng.pdf


## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 09 February 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
