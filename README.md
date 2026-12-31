# Customer Segmentation (RFM and k-means)

## Question
Which groups of customers does an online retailer have, and what
could the business do for each?

## Data
UCI "Online Retail II": December 2009 to December 2011.
The data file is not included here.

## Method
- Removed duplicates, rows without customer ID, cancellations,
  non-positive quantities and prices, and non-product entries
- Built Recency, Frequency and Monetary values for 5,852 customers
- Applied a log transform and standard scaling
- Chose 4 clusters with k-means (silhouette about 0.365)

## Results
| Segment             | Customers | Revenue |
|---------------------|-----------|---------|
| Champions           | 20%       | 73%     |
| Slipping regulars   | 25%       | 17%     |
| Recent light buyers | 21%       | 6%      |
| Lapsed one-time     | 34%       | 4%      |

![Segments](segments.png)

## Suggested actions (untested)
- Champions: early access and priority service
- Slipping regulars: win-back offers
- Recent light buyers: encourage repeat orders
- Lapsed one-time: low-cost email only

## Limitations
- Cluster separation is moderate
- Cancelled purchases may still be counted in spending
- Segment names are my interpretation; "one-time" is the typical
  (median) customer in that group
- Revenue is not profit
