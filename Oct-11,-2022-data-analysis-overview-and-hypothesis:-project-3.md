## Research Aim:
Leverage key words associated with each database publication to understand the trends in database content and topics over time.

## Research Questions:
1. What are the most common keywords associated with old databases (published more than 20 years ago), databases published 10 to 20 years ago, and recent databases (published in the last 10 years)?

**Hypothesis**: The most common keywords associated with databases will change over time as different areas of scientific research are highlighted throughout the years.

**Methods**: Document all databases in the JL_DB and their associated keywords, then sort the databases by their year of publication into the categories above. Then, find the 10 most common keywords associated with databases published in each category and the number of databases associated with them.

**Visualization**: Interactive bubble map, line graph?, pie chart/s?

2. When are the first databases using "DNA", "COVID", and "Protein" published and what is the evolution over time of these keywords?

**Hypothesis**: "DNA" and "Protein" are present in old databases published over 20 years ago, and the frequency of databases published with those keywords steadily rises, and continues to rise, over time. "COVID" was not present in older databases, but saw a huge spike in the last couple years and still remains extremely common in database names.

**Methods**: Document all appearances of the keywords "DNA", "COVID", and "Protein" in databases recorded in the JL_DB, the number of databases published for each keyword each year, and the dates of the keywords' first appearances. Then, quantitatively analyze the changes in the number of new databases published each year for all 3 keywords.

**Visualization**: line graph, pie chart/s, bar graph/s

3. Are databases with a high or medium number of citations less susceptible to being discontinued than databases with low or no citations?

**Hypothesis**: Databases with more citations are less likely to be discontinued than databases with less citations, comparatively.

**Methods**: Document each database in the JL_DB, whether it was discontinued or not, and the number of citations it received. Then, sort the databases by number of citations received and analyze whether a trend appears in whether or not the database was continued based on the number of citations.

**Visualization**: Scatterplot

## Dataset Description:
31632 entries (1 entry per database and keywords), each database may have several entries according to the number of keywords associated with that database. In Tab 2, the complete list of keywords included is available. Databases never published online are excluded.

## Variables Included:
- db_id: unique identifier for the database in the JL_DB dataset
- resource_name: name of the database
- first_publication: date of the first article publication of the database
- available_2022: TRUE if the database is available online in 2022, FALSE if not
- keywords: keywords associated with the database

