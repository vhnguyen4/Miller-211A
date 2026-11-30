Miller Center Presidential Speeches
---

# Immigration in American Presidential Speeches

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

We investigated this question by examining:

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

Out of the 1,059 presidential speeches, 845 were from 1861—the start of Abraham Lincoln’s presidency—and onwards. Of these speeches, 93 were classified as restrictive, 74 as welcoming, and 20 as neutral; the remaining 658 speeches were classified as irrelevant to immigration.



### Finding 2: Immigration Rhetoric by Speech Type

We also wanted to see which types of presidential speeches contained the most welcoming and restrictive language surrounding immigration.


![Restrictive vs. Welcoming Speeches by Type](images/speech_types.png)
*Figure 2. Restrictive vs. Welcoming Speeches by Type*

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

State of the Union addresses had the highest number of speeches in both classifications, with 47 restrictive speeches and 32 welcoming speeches. Address / Speech was the second most common speech type in both classifications.



### Finding 3: Immigration Rhetoric Over Time

To better understand how immigration has been viewed throughout American history, we looked at the distribution of restrictive and welcoming speeches since Lincoln’s presidency.

#### Distribution Across Time
 
![Distribution of Restrictive vs. Welcoming Speeches Over Time](images/density.png)
*Figure 3. Distribution of Restrictive vs. Welcoming Speeches Over Time (1861-2026)*

This graph shows how restrictive and welcoming speeches were distributed across different years. The peaks identify periods where speeches of each classification were more concentrated.

We also compared the number of restrictive and welcoming speeches by decade.


![Restrictive vs. Welcoming Speeches by Decade](images/decades.png)
*Figure 4. Restrictive vs. Welcoming Speeches by Decade*

The number of welcoming and restrictive speeches varies across decades, with it being predominantly restrictive in the later half of the 19th century to the beginning half of the 20th; this is then switched to welcoming in the latter half into the 21st century, though there was still an increase in restrictive rhetoric in the beginning of the 2020s.

This is further illustrated by the following graph, where the number of restrictive speeches bulged around the beginning of the 20th century, narrowed in the mid-1900s, and increased again in 2020; this is juxtaposed with the number of welcoming speeches, which remained relatively low (or narrow) until the mid-1900s, where it began to bulge.


![Distribution of Welcoming vs. Restrictive Immigration Speeches Over Time](images/violin.png)
*Figure 5. Distribution of Welcoming vs. Restrictive Immigration Speeches Over Time (1861-2026)*

#### Presidents With The Most Restrictive Speeches

To specify how immigration was discussed across different presidential terms, we compared restrictive and welcoming speeches by each president.


![Restrictive and Welcoming Speeches by Presidency](images/presidency_counts.png)
*Figure 6. Restrictive and Welcoming Speeches by Presidency*

This graph illustrates how immigration did not become a consistently major point of discussion until the late 1990s, starting with Bill Clinton. Interestingly, there were no major spikes in presidential discussion of immigration when major legislation like the 1917 Immigration Act and the 1965 Immigration and Nationality Act were passed (the former during Woodrow Wilson’s presidency, and the latter during Lyndon B. Johnson’s presidency).


![Percentage of Restrictive vs. Welcoming Speeches by President](images/presidents.png)
*Figure 7. Percentage of Restrictive vs. Welcoming Speeches by President*

Beyond looking at the number of welcoming or restrictive speeches, we also looked at the proportion of speeches. We see that of the 26 presidents who discussed immigration in their speeches, seven were restrictive throughout their presidencies, whereas six were more welcoming; the other 13 had mixed views to varying degrees.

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

Trump had the highest number of restrictive speeches, with 31, while Obama had the highest number of welcoming speeches, with 20.

These findings show how welcoming and restrictive language surrounding immigration has varied across different presidents.

---

## Interpretation
We see a relatively more restrictive view of immigration from 1880 to the 1940s; this is consistent with the legislation passed during that period, like the 1882 Chinese Exclusion Act—which was the first federal law to restrict immigration specifically barring the entry of a specific nationality. This was later expanded to include the creation of the Dillingham Commission (1907-1911), which was a joint congressional and presidential commission that created the framework for the 1917 Immigration Act—which restricted immigration from Africa, Asia, and Latin America, as well as introduced a literacy test to restrict immigration from Eastern and Southern Europe; additionally, the 1921 and 1924 Immigration Acts added national origins quotas based on census data the commission collected, thereby restricting immigration from non-Northern and Western Europe.

These attitudes shift following the 1950s, where we see an uptick in presidential speeches that are welcoming to immigrants; following World War II, there were more policies allowing the immigration of foreign wives who married American soldiers. This, in addition to the Civil Rights Movement, created an environment for the 1965 Immigration and Nationality Act to pass in Congress, which replaced the national origins quota system with a preference system based on family relations and skills. This welcoming rhetoric continued following the Vietnam War, which compelled Congress to pass the 1980 Refugee Act. The final major immigration act was passed in 1990, which increased annual immigration.

Despite the various immigration laws signed into action, immigration did not become a major point for discussion until the 2000s; 2001 was when the DREAM (Development, Relief, and Education for Alien Minors) Act was introduced, and 2006 was the introduction of the Secure Fence Act, which strengthened surveillance and led to more barriers along the U.S.-Mexico border. These discussions regarding immigration continued into the 2020s, as immigration became a major talking point.

In this contemporary period, Barack Obama and Joe Biden were among the presidents with the most welcoming speeches, while Donald Trump had the most restrictive speeches, as shown in the tables and chart above. However, discussions about immigration do not occur in a vacuum, but rather reflect larger anxieties regarding foreign conflicts and national identity.

---

## Conclusion and Limitations

### Conclusion

In conclusion, immigration seems to be discussed during major moments in American history or during presidencies in which immigration became a focal point of the president's term.

### Limitations

Although we used a hand-validated list to help with the LLM labeling process, we do not know the full context behind every speech classified as relevant to immigration. Since we reached approximately 95% accuracy during testing, there may also be speeches related to immigration that the AI missed or incorrectly classified.

### Possible Future Research

If we were to continue this research, we could manually review more speeches to better understand their historical context and improve the accuracy of the LLM labeling. We could also take a closer look at the historical events and immigration policies that may have influenced the way presidents discussed immigration throughout their terms.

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
