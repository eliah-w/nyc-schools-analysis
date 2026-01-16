# 📊 School Directory Exploration

## Data

* High School Directory dataset: [high-school-directory.csv](./data/high-school-directory.csv)
* Jupyter notebook: [directory_exploration.ipynb](./notebooks/directory_exploration.ipynb)

## Key Insights

### The special case of schools in Staten Island
The dataset shows several unique characteristics of schools in Staten Island compared to the other boroughs.
For context, Staten Island has a [significantly smaller population](https://en.wikipedia.org/wiki/Staten_Island#Demographics) than other boroughs in NYC.

* Staten Island has only *10 schools*. The other boroughs have *80-121* schools.
* Schools there are much larger with an average of *1847* students. Next is Queens with an average of *1046* students, and the Bronx has only *490* students per school on average.
* There are only *2* school types, compared to *9-11* different school types in the other boroughs.
* The borough offers only two school types, but the number of average programs is much higher(*5* vs. *1-2*). This could suggest that specialized schools offer fewer programs, and that larger schools tend to offer more programs.
* Every single school (*100%*) in Staten Island is functionally accessible, while the other boroughs only have *64%-79%* of schools functionally accessible.

### Distribution of school types

* The majority of specialized schools (*36*) are CTE schools (Career and Technical Education).
* There are *8* all-girl schools and *3* all-boy schools.
