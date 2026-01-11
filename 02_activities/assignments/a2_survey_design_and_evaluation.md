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
```
The purpose of this survey is to identify the key factors contributing to high turnover rates among entry and lower-level employees at the company. By understanding the employees' experiences, satisfaction, and reasons for leaving, the company aims to develop strategies to improve retention and overall job satisfaction.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
Target population: All current and recently departed entry and lower-level employees at the company
Sampling frame: A list of all current entry- and lower-level employees, as well as contactable former employees who left within the past 12 months
Sampling units: Individual employees (current and former)
Sampling strategy: Stratified random sampling. Could stratify based on different departments and job roles to capture diverse perspectives
Observational units: Individual employees (current and former)
```

Your 5-10 question survey:
```
1.How long have you worked (or did you work) at the company?
2.What department do/did you work in?
3.What are/were the main reasons you considered leaving (or left) the company? (Select all that apply: compensation, management, workload, career growth, work-life balance, company culture, other)
4.How satisfied are/were you with your job overall? (1 = Very dissatisfied, 5 = Very satisfied)
5.How would you rate communication and support from your direct supervisor? (1 = Very poor, 5 = Excellent)
6.What changes would most improve your job satisfaction? (Open-ended)
7.Did you feel you had opportunities for advancement within the company? (Yes/No/Not sure)
8.How likely are you to recommend the company as a good place to work? (1 = Not at all likely, 5 = Extremely likely)
9.Were you provided with adequate training and resources to perform your job? (Yes/No)
10.Any additional comments or suggestions? (Open-ended)
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type - Stratified design with probability sampling. Stratification based on province/census metropolitan area levels. Sampling is from one randomly selected household member aged 15 and older
2. Sample size - Around 50,000 units were used. 
3. Target population - People 15 years and older living in the 10 provinces of Canada. Excludes full time (> 6 months) residents of institutions
4. Sampling frame - All phone numbers obtained
5. Survey mode(s) - Electronic questionnaire or computer assisted telephone interviewing. Rejective sampling was used to refine the groups and change the survey modes. All volunteers do a long interview but non-volunteers are randomly split into 2 groups for a long or short interview. 
6. Timeline - Collection of information every 5 years, collects information from the past 12 months preceeding interview date
7. Response rate - 41.9%
8. Weights - Weighting factors were used to calculate estimates of the number of people having one or several given characteristics. Bootstrap weights were also used for the purpose of design-based variance estimations to make the target population with certain characteristics representative of independent estimates.
9. Data processing - Used the SSPE standard set of generalized processing. Includes the listed cleaning and imputation below.
10. Cleaning, imputation, etc - Edits were made both automatically and manually at various stages using data like birthdate to correlate with the respondant's age. Our of range values were identified and edited out with the CATI system. If the interviewer was unable to correctly resolve any detected errors, the error was forwarded to the head office. Imputations were made using donor records through a score function. High donor scores which meant a closely matching record were used to fill missing information. 
11. Sources of error - Sampling error as estimates based on the sample will vary versus a complete census. Non-sampling error from nonresponses, or selection bias due to imperfect coverage. 
12. Limitations, known biases, etc - Minimum sample sizes were determined to ensure estimates would have acceptable sampling variability at the stratum level. Questions related to income had high non-response rates and received responses had rough estimates. 
13. Link to documentation and any additional sources used - https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 14 January 2026`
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
