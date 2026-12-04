# Task 6 report
Student ID: s24072929  
Variant: 1 (24072929 % 4)

## Part A — Who will leave?
- I used city, plan, contract, age, tenure_months, monthly_fee_tg, data_used_gb, support_calls_90d, late_payments_12m and outages_90d. I also marked customers with at least three support calls.
- I left out customer_id because it only identifies a row. I used churned only as the answer. I left out days_since_last_login because the June export can include activity after 1 June.
- My precision at 10% was 0.543. In five folds, I picked the top 120 of 1,200 customers each time. Of the 600 picked, 326 left. Each score came from a model trained on the other folds.
- I only checked June customers. The share who leave in September may change.

## Part B — Customer types, and records to check
- I used spend, data, voice minutes, roaming days and top-ups. I scaled each column so tenge would not count more just because the numbers are larger. I left out both ID columns.
- I tried 2 to 8 groups with K-means. Four groups had the best silhouette score (0.543). The values below are group medians.
- Group 1 uses the most voice minutes (901), with only 8 GB of data.
- Group 2 uses the most data (about 40 GB) and spends one day roaming.
- Group 3 has the lowest bill (2,979 tenge) and uses only 4 GB of data.
- Group 4 travels more, with 9 roaming days and 6 top-ups.
- I used Huber regression to estimate the bill from the four usage measures. I chose the 40 largest gaps in either direction. Even the smallest gap on the list was about 2,492 tenge.

## Part C — Support messages
- I removed the helpdesk reference and used the customer's words. In five folds, each old ticket got one prediction from the other folds. The mean F1 across the four topics was 0.828.
- Account had strong terms like “app”, “number” and “profile”. Many tickets ask about personal details or app access.
- Billing had “payment”, “price” and “month”. These fit questions about charges.
- Device had “router”, “modem” and “hotspot”. The equipment name often helps.
- Network had “network”, “district” and “outage”. These point to connection problems in an area.
