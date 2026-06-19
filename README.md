# rerouting-stockholm
Where we put our files to finish a 2-day hackathon project with AI Sweden and Digital Earth Sweden

## What it is

### Context
Stockholm streets, like any other set of streets really, are vital to the livelihood and resilience of the city and its people. 
We would want it to be available all the time and when it was not, day-to-day life can be sustained as normal as possible and the condition not aggravate. 
In short, we'd prefer if:
- they have near 0 downtime and
- the people running the city know exactly what to do with the alternative streets once one (or some) of them is out of order (due to God forbid war and stuffs), e.g. keeping tabs of the streets that suddenly become more important (chokeholds).


### So what is it really
The project's main purposes are:
1. preventive.
   Score and rank for prioritisation of streets maintenance by having 2 factors to consider: their natural vulnerability and their importance to the city network
2. reactive.
   Rerank the streets once one (or some) of them is out of order, using graph network analysis with PageRank and edge betweenness measures where the streets are edges

The end result is an interactive dashboard with simulations of the closing of one or more streets

(Granted the repo name is a bit misleading hehe.)
