# Task 6 report
Student ID: S24072929  
Variant: 1 (24072929 % 4)

## Part A — Who will leave?
- I used city, plan, contract, age, tenure_months, monthly_fee_tg, data_used_gb, support_calls_90d, late_payments_12m and outages_90d. I also marked customers with at least three support calls.
- I left out customer_id because it only identifies a row. I used churned only as the answer. I left out days_since_last_login because the June export can include activity after 1 June, and the September file was exported on a different day, so the column does not mean the same in both files.
- My precision at 10% was 0.543. In five folds, I picked the top 120 of 1,200 customers each time. Of the 600 picked, 326 left. Each score came from a model trained on the other folds.
- My model is logistic regression, so it adds effects in a straight line and can miss combinations of columns. I also only checked June customers, and the share who leave in September may change.

## Part B — Customer types, and records to check
- I used spend, data, voice minutes, roaming days and top-ups. I scaled each column so tenge would not count more just because the numbers are larger. I left out both ID columns.
- I tried 2 to 8 groups with K-means. Four groups had the best silhouette score (0.543). The values below are group medians.
- Group 1 uses the most voice minutes (901), with only 8 GB of data.
- Group 2 uses the most data (about 40 GB) and spends one day roaming.
- Group 3 has the lowest bill (2,979 tenge) and uses only 4 GB of data.
- Group 4 travels more, with 9 roaming days and 6 top-ups.
- I used Huber regression to estimate the bill from the four usage measures. I chose the 40 largest gaps in either direction. Even the smallest gap on the list was about 2,492 tenge, while the next customer had about 827.

## Part C — Support messages
- I removed the helpdesk reference and used the customer's words. In five folds, each old ticket got one prediction from the other folds. The mean F1 across the four topics was 0.828.
- Account had strong terms like “app”, “number” and “profile”. Many tickets ask about personal details or app access.
- Billing had “payment”, “price” and “month”. These fit questions about charges.
- Device had “router”, “modem” and “hotspot”. The equipment name often helps.
- Network had “network”, “district” and “outage”. These point to connection problems in an area.
- BBecause these are words a person would use for the topic, the model learned real meaning and not the helpdesk code.


## Conclusion
- In Part A, I checked the 10% of customers with the highest scores. About 54% of them had left the company. I left out days_since_last_login because the June file included login information from after 1 June.
- In Part B, I found four customer groups and picked 40 bills to check. These bills had the biggest gaps between the actual cost and the cost I expected from each customer’s usage.
- In Part C, my model got a macro-F1 score of 0.828 on old tickets. I removed the helpdesk code because it can change over time. I still need the real answers to check how well the models work on the new data.