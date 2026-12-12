# Miller 211A

Immigration has played an important role in shaping American society, politics, and national identity. Presidential speeches provide insights into how political leaders have discussed immigration and how their rhetoric has changed over time. This repository is a project that seeks to examine how the topic of immigration has varied across different presidential terms. 

Research Question:
How has the topic of immigration varied across different presidential terms, from the Civil War to today?
We investigated this question by examining:
How immigration-related rhetoric has changed over time.
Which types of presidential speeches contain welcoming or restrictive immigration rhetoric.
How welcoming and restrictive rhetoric varies across presidential terms.

Our dataset comes from the Miller Center, a nonpartisan institution at the University of Virginia that explores how the American presidency meets national priorities and engages scholars with leading citizens to help solve major problems. The Miller Center has speeches spanning from the first presidency (George Washington) to the second Donald Trump presidency. A link to download and view the data can be found here. For the purposes of the research question (since we are looking at speeches from the Civil War to today), we will look at speeches from 1861–2026. 

In order to run/replicate this project:
Run immigration_keywords.ipynb to get the immigration_keywords_speech.csv, which provides a count of immigration-related keywords. This will facilitate descriptive statistics, such as which words are spoken more frequently compared to others, which presidents discuss immigration more than others, etc. 
Once a randomly selected amount of speeches are hand-validated (in our case, we used 34 speeches), have the LLM label them as someone hand-validates the same list of speeches. Once both are done, compare the two to see if the LLM was accurate enough to run the entire dataset. In our case, the LLM labelled with 95% accuracy, so we were comfortable letting it run through our entire dataset, which cost about 5,000,000 tokens. 
Before using an LLM on the entire dataset to label each speech as welcoming/restrictive/neutral/not relevant/unclear, compare the LLM of choice to a hand-validated list of a few entries to ensure that the LLM labels each speech as accurately as it can. This can be done in the gemini_tester.ipynb file in the LLM_Files folder. 
Once the LLM is done labelling the dataset, analyze the data. We looked at counts of all speeches and their label, types of speeches that were labelled as welcoming and restrictive, compared presidents who had speeches that were welcoming and restrictive, and speeches over time to see how/when major speeches about immigration were held. 

## Team Roles:
### Noah Giddens: LLM Lead 
Created the LLM As Judge code and processed the dataset. 

### Ashley Gonzalez: Website Design Lead
Built the website and assisted in editing visuals. 

### Justin Lau: Visuals and Organiaztion Lead
Ran analysis and created visuals for the website. 

### Vy Nguyen: Keywords and Writing Lead
Defined immigration keywords and welcoming/restrictive speeches, and assisted with editing checkpoints and the website. 