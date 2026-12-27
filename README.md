# Why are some US states more dangerous for drivers?

**About:** I am Mehrdad, a computer science student in Łódź. This is part of my data analytics portfolio.

## 1. My question
Which factors are linked to road deaths in the USA?

- Do states with more alcohol or speeding in their accidents also have more accidents?
- Which states are similar to each other?

## 2. Data and source
50 states and Washington, D.C. Source: [Bad Drivers, FiveThirtyEight](https://github.com/fivethirtyeight/data/tree/master/bad-drivers) (CC BY 4.0).

## 3. Tools
Python, pandas, statsmodels, scikit-learn, Matplotlib

## 4. What I did
- Gave the long column names short names.
- Compared the states and calculated correlations.
- Used a linear regression with three factors.
- Made three groups of similar states with KMeans.

## 5. What I found
**States:** South Carolina and North Dakota are the most dangerous (23.9 drivers per billion miles). Washington, D.C. is the safest (5.9).

![States](images/states.png)

**Factors:** alcohol, speeding and earlier accidents explain only 5% of the differences between the states.

![Factors](images/factors.png)

**Groups:** the states can be divided into three groups, but the borders are not sharp.

![Groups](images/groups.png)

## 6. What was tricky in this project
- The result is "no clear link", and this is also a result. It would be wrong to search for a nicer chart until something looks strong.
- The columns show the share of drivers *in fatal accidents* who had drunk alcohol. They do not show how many people drink and drive in a state.

## 7. Limits
- Only 51 rows, and the data is from 2009-2012.
- Type of roads, distance to a hospital and weather can be important, and they are not in this data.

## 8. How to run it
```
pip install -r requirements.txt
jupyter notebook road_deaths.ipynb
```
Then choose Run All. It also works in Google Colab.

Credit: project idea from [DataCamp](https://www.datacamp.com/blog/data-analytics-projects-all-levels).
