---
Miller Center Presidential Speeches
---

# Immigration in American Presidential Speeches

### An analysis of presidential speeches, focusing on those during the Civil War to present day.

**COMPSS 211A — Final Research Project**

**Team Members:** Noah, Vy, Justin, Ashley

---

## Navigation

- [Social Science Relevance](#social-science-relevance)
- [Research Question](#research-question)
- [Data and Methods](#data-and-methods)
- [Key Findings](#key-findings)
- [Interpretation](#interpretation)
- [Conclusion and Limitations](#conclusion-and-limitations)
- [Data and References](#data-and-references)

---

## Social Science Relevance

Immigration has played an important role in shaping American society, politics, and national identity. Presidential speeches provide insight into how political leaders have discussed immigration and how their rhetoric has changed throughout American history.
By examining these speeches, we can better understand how immigration has been discussed over time, how the topic has been viewed, and which groups may have been targeted in immigration-related rhetoric and policy debates. Our analysis focuses on rhetoric rather than directly measuring policies or identifying every targeted group.
This research also contributes to our understanding of political communication, public discourse, and immigration-related debates in the United States.

## Research Question

**How has the topic of immigration varied across different presidential terms, from the Civil War to today?**

We investigate this question by examining:

- How immigration-related rhetoric has changed over time.
- Which types of presidential speeches contain welcoming or restrictive immigration rhetoric.
- How welcoming and restrictive rhetoric varies across presidential terms.

---

## Data and Methods

### Dataset

Our dataset comes from the Miller Center Presidential Speeches collection.

| Dataset characteristic | Description |
| --- | --- |
| Total speeches | 1,059 |
| Full collection | 1789–2026 |
| Research focus | 1861–2026 |
| Unit of analysis | One presidential speech |
| Data source | Miller Center |
| Analysis language | Python |
| Visualization library | Plotnine |

The original Miller Center dataset covers presidential speeches from 1789 to 2026, while our research question focuses on the period from the Civil War to the present day.
Each speech record includes the president, year, title, speech type, word count, and speech text.

### LLM Classification

In order to analyze the context of presidential speeches, we used LLM labeling to identify speeches with welcoming and restrictive connotations surrounding immigration. 
After the LLM completed its labeling, we conducted exploratory data analysis to examine our findings.

The LLM was instructed to assign one of the following five labels:

- **Welcoming:** The text expresses a positive attitude towards immigration and immigrants/refugees, emphasizes American openness towards migrants, or calls for humanitarian support for migrants/refugees.
- **Restrictive:** The text expresses a negative attitude towards immigration and immigrants/refugees; emphasizes border security, legal limits, deportation, or national security concerns regarding immigration; or calls for stricter immigration policies.
- **Neutral:** The text does not express a clear positive or negative attitude towards immigration and immigrants/refugees; it is neither particularly welcoming nor restrictive.
- **Unclear:** The text does not contain enough context to determine the attitude towards immigration and immigrants/refugees.
- **Not relevant:** The text is functionally not related to immigration or immigrants/refugees.

The LLM was also instructed to provide a short, one-sentence explanation for each classification.

After the LLM completed its labeling, we conducted exploratory data analysis to examine our findings.

The final labeled dataset contained four of the five possible classifications, with no speeches labeled as unclear.

**Methodology source:** [LLM Classification Notebook](https://github.com/vhnguyen4/Miller-211A/blob/main/ai_junk/gemini_fullrun.ipynb)

### Research Process

1. Collect and organize presidential speeches.
2. Prepare the speech text and associated metadata.
3. Manually examine a subset of speeches for validation.
4. Use an LLM to classify the speeches.
5. Conduct exploratory data analysis using Python and Pandas.
6. Create visualizations using Plotnine.

A manually labeled set of speeches was used to help develop and evaluate the prompt. The testing notebook reports an error rate of approximately 5.3%, corresponding to 94.7% agreement with manual labels after excluding unclear cases. This is agreement on the testing sample, not a verified accuracy rate for the full dataset or an independent held-out evaluation.

---

## Key Findings

### Finding 1: Overall Immigration Classification

After using the LLM to classify the presidential speeches, we found that most of the speeches were not relevant to immigration. Among the speeches related to immigration, more were classified as restrictive than welcoming.

![Immigration Speeches by LLM Label](images/classification.png)

*Figure 1. Immigration Speeches by LLM Label*

| Classification | Number of Speeches |
| --- | ---: |
| Not Relevant | 848 |
| Restrictive | 101 |
| Welcoming | 85 |
| Neutral | 25 |
| Total | 1,059 |

Out of the 1,059 presidential speeches, 101 were classified as restrictive, 85 as welcoming, and 25 as neutral. The remaining 848 speeches were classified as not relevant to immigration.

### Finding 2: Immigration Rhetoric Over Time

To better understand how immigration has been discussed throughout history, we looked at the distribution of welcoming and restrictive speeches over time.

![Distribution of Welcoming vs. Restrictive Speeches Over Time](images/density.png)

*Figure 2. Distribution of Welcoming vs. Restrictive Speeches Over Time*

This graph shows how welcoming and restrictive speeches are distributed across different years. The peaks help us identify periods when speeches with each classification were more concentrated.

We also compared the number of welcoming and restrictive speeches by decade.

![Welcoming vs. Restrictive Speeches by Decade](images/decades.png)

*Figure 3. Welcoming vs. Restrictive Speeches by Decade*

The number of welcoming and restrictive speeches varies across decades. The 2010s had the highest number of welcoming speeches, with 19 speeches. In the 2020s, nine speeches were classified as welcoming.

### Finding 3: Immigration Rhetoric by Speech Type

We also wanted to see which types of presidential speeches contained the most welcoming and restrictive language surrounding immigration.

![Welcoming vs. Restrictive Speeches by Type](images/speech_types.png)

*Figure 4. Welcoming vs. Restrictive Speeches by Type*

| Speech Type | Restrictive | Welcoming |
| --- | ---: | ---: |
| State of the Union | 47 | 32 |
| Address / Speech | 14 | 16 |
| Remarks / Statement | 9 | 8 |
| Inaugural Address | 7 | 5 |
| Message | 5 | 6 |
| Convention Speech | 5 | 3 |
| Press Conference | 4 | 3 |
| Veto Message | 3 | 3 |
| Other | 3 | 3 |
| Farewell Address | 1 | 5 |
| Debate | 2 | 1 |
| Proclamation | 1 | 0 |

State of the Union addresses had the highest number of speeches in both classifications, with 47 restrictive speeches and 32 welcoming speeches. Address / Speech was the next most common speech type in both classifications.

### Finding 4: Immigration Rhetoric by President

To explore how the topic of immigration has varied across different presidential terms, we compared welcoming and restrictive speeches by president.

![Percentage of Welcoming vs. Restrictive Speeches by President](images/presidents.png)

*Figure 5. Percentage of Welcoming vs. Restrictive Speeches by President*

This graph shows the percentage of welcoming and restrictive speeches for each president. It only includes speeches classified as welcoming or restrictive, rather than all speeches by each president.

#### Presidents with the Most Restrictive Speeches

| President | Restrictive Speeches |
| --- | ---: |
| Donald Trump | 31 |
| Herbert Hoover | 9 |
| Calvin Coolidge | 6 |
| George W. Bush | 6 |
| Grover Cleveland | 6 |
| Benjamin Harrison | 5 |
| Theodore Roosevelt | 5 |

#### Presidents with the Most Welcoming Speeches

| President | Welcoming Speeches |
| --- | ---: |
| Barack Obama | 20 |
| Joe Biden | 9 |
| Ronald Reagan | 7 |
| Abraham Lincoln | 5 |
| Lyndon B. Johnson | 5 |

Donald Trump had the highest number of restrictive speeches, with 31, while Barack Obama had the highest number of welcoming speeches, with 20.

These findings show how welcoming and restrictive language surrounding immigration has varied across different presidents.

---

## Interpretation


The first major rise occurred shortly before 1900 and around the time of World War I. These periods may be connected to historical events such as the Chinese Exclusion Act and wartime internment.

The distribution then declines before rising again around the 2000s. This more recent period includes events such as 9/11 and the presidencies of Barack Obama, Donald Trump, and Joe Biden.

Both welcoming and restrictive speeches were especially prominent during the 2010s and 2020s. Barack Obama and Joe Biden were among the presidents with the most welcoming speeches, while Donald Trump had the most restrictive speeches, as shown in the stacked bar chart.

---

## Conclusion and Limitations

### Conclusion

In conclusion, immigration seems to be discussed during major moments in American history or during presidencies in which immigration became a focal point of the president's term.

### Limitations

Although we used a hand-validated list to help with the LLM labeling process, we do not know the full context behind every speech classified as relevant to immigration.

Since we reached approximately 95% accuracy during testing, there may also be speeches related to immigration that the AI missed or incorrectly classified.


### Possible Future Research

If we were to continue this research, we could manually review more speeches to better understand their historical context and improve the accuracy of the LLM labeling.

We could also take a closer look at the historical events and immigration policies that may have influenced the way presidents discussed immigration throughout their terms.



---

## Data and References

**Data Source**

[Miller Center Presidential Data](https://data.millercenter.org/)

[Miller Center Presidential Speeches](https://millercenter.org/the-presidency/presidential-speeches)

**Project Repository**

[COMPSS 211A — Miller-211A](https://github.com/vhnguyen4/Miller-211A)

**Research Tools**

- Python
- Pandas
- NumPy
- Plotnine
- Gemini LLM

---

COMPSS 211A | Final Research Project

Noah, Vy, Justin, Ashley
