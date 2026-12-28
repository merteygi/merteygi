# Mert Eygi · Data Analytics & Data Science

Utrecht, Netherlands · [LinkedIn](https://www.linkedin.com/in/merteygi/)

I’m an engineer by training with around eight years of experience in analytics and data science across telecom, e-commerce and retail. I’m most curious about the moments when the numbers challenge what we expect. I work with teams to understand what’s driving the change, test possible explanations and decide what to do next.

## Retail & e-commerce

**When several stores need the same stock, who gets it first?**

My [replenishment workflow](https://github.com/merteygi/retail-replenishment) separates what a store needs from what the warehouse can send. It checks assortment rules, reserves stock for online orders and records the reason for each [transfer decision](https://github.com/merteygi/retail-replenishment/blob/main/examples/recommendations.csv).

These four projects are simplified versions of tools I developed for retail teams. Each includes a workflow diagram, runnable Python and tests. The examples use synthetic data and illustrative settings.

| Project | Decision | What to look for |
| --- | --- | --- |
| [Retail replenishment](https://github.com/merteygi/retail-replenishment) | How much stock can each store receive? | A sale in medium can prompt a check of small and large. Zero sales mean little if those sizes were unavailable. |
| [Executive sales reporting](https://github.com/merteygi/executive-sales-reporting) | Is a shirt launch underperforming? | Dutch Home Shirt sales fell **68%** over the reporting week but rose **20%** when comparing the first two selling days of each launch. |
| [Product alternatives](https://github.com/merteygi/product-alternatives) | Which substitute should a shopper see first? | A shoe with a different name outranks an exact name match because its fit and playing surface are a better match. |
| [Google Shopping labels](https://github.com/merteygi/shopping-product-labels) | Where should we review ad spend or test more exposure? | I combined Shopping and Performance Max data to label each variant by clicks and return on ad spend. The team can separate listings that attract costly traffic from promising products with little exposure. |

## More analyses

| Question | Approach | What to look for |
| --- | --- | --- |
| [Which stores should get the last five pairs?](https://github.com/merteygi/SQL_Examples/tree/main/retail) | SQL · Python tests | Why a smaller shortfall can be worth filling first in a simulated allocation |
| [Would a different attribution model change the budget discussion?](https://github.com/merteygi/AttributionModels) | Python · Markov chains | Instagram moves up a place. What evidence would justify moving spend? |
| [Are the same customers coming back?](https://github.com/merteygi/cohort_analysis_demo) | Streamlit · pandas · [SQL](https://github.com/merteygi/SQL_Examples/blob/main/retention.sql) | Two months with identical retention can have completely different returning buyers |
| [Which departures should operations flag?](https://github.com/merteygi/DS_Classification_for_Flight_Data) | Classification · time-based evaluation | How recorded delay causes can leak the outcome into a prediction |

## Outside work

I built [Photo Organizer](https://github.com/merteygi/photo-organizer) to organise and verify copies of a personal photo archive. [Photo Atlas](https://github.com/merteygi/photo-atlas) lets me explore those memories by place and time.
