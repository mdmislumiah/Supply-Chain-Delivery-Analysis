# Supply-Chain-Delivery-Analysis
Power BI report on 180,519 order lines from the DataCo supply chain dataset, showing which shipping modes that caused late deliveries and what it means for sales and profit.
## The problem

DataCo sells sporting goods, clothing and electronics to customers in five markets. Each order is sent with one of four shipping modes, and each mode has a promised number of days.

The promise is usually broken. Out of 172,765 shipped order lines, 98,977 took longer than promised. That is 57.3%, and those lines hold $18.1M of the $31.6M net sales.

## Purpose

The report is for a supply chain or logistics manager who has to decide what to fix first. It answers four questions:

1. Which shipping modes break the promise, and by how many days?

2. Is the delay worse in certain markets or months?

3. Where is money lost on orders?

4. How much order value is cancelled or suspected of fraud?

## Report pages

All pages share one menu. All except About also share the filters for year, month, market, customer segment and shipping mode. The filters stay on when you change page.

### 1. Overview

![image alt](https://github.com/mdmislumiah/Supply-Chain-Delivery-Analysis/blob/a9fd4ae86a8dd8fc53d75b7235b14c2b5a45640e/Images/1-Overview.png)

On-time delivery, shipping days, net sales and profit margin, each with a few supporting numbers. Below them are the monthly trends and two scorecards, one by shipping mode and one by market. A manager with one minute only needs this page.

### 2. Delivery

![image alt](https://github.com/mdmislumiah/Supply-Chain-Delivery-Analysis/blob/39a09f2703f77caf25263fe98b9be2b7aaa9d120/Images/2-Delivery.png)

This is the main page. It splits every shipped line into early, on time, one day late, and two or more days late, then compares promised days with actual days for each shipping mode.

### 3. Markets

![image alt](https://github.com/mdmislumiah/Supply-Chain-Delivery-Analysis/blob/39a09f2703f77caf25263fe98b9be2b7aaa9d120/Images/3-Market%20%26%20Consumers.png)

Late deliveries for 23 regions and five markets, next to sales by market and customer segment. It checks whether the delay is a local problem.

### 4. Profitability

![image alt](https://github.com/mdmislumiah/Supply-Chain-Delivery-Analysis/blob/39a09f2703f77caf25263fe98b9be2b7aaa9d120/Images/4-Profitability.png)

Profit by month, margin by discount band, profit and losses by market, and a table of products with their margin and share of loss-making lines.

### 5. Order Risk

![image alt](https://github.com/mdmislumiah/Supply-Chain-Delivery-Analysis/blob/39a09f2703f77caf25263fe98b9be2b7aaa9d120/Images/5-Order%20Risk.png)

Order lines by status, the value of cancelled and suspected-fraud lines, and the payment type behind them.

### 6. Order List

![image alt](https://github.com/mdmislumiah/Supply-Chain-Delivery-Analysis/blob/39a09f2703f77caf25263fe98b9be2b7aaa9d120/Images/6-Order%20List.png)

One row per order, with its own filters for delivery result, order status and region. Someone in operations can use it to find the late orders behind a percentage.

### 7. About

![image alt](https://github.com/mdmislumiah/Supply-Chain-Delivery-Analysis/blob/39a09f2703f77caf25263fe98b9be2b7aaa9d120/Images/7-About.png)

Definitions of the measures, main findings and limits of the data, so a reader can check a number without asking me.

## Analytical approach

The source is one wide file. I split it in Power Query into an order table with one row per order line, and separate tables for customers, products and territories. A calendar table connects the dates.

I added columns for delay days, delivery result, discount band, and whether a line was shipped and valid. Delivery is measured on shipped lines. Sales and profit leave out orders that were cancelled or suspected of fraud.

To find the cause of the delay I compared the late share by month, by market and by shipping mode. Only the shipping mode made a real difference.

One result needed a second look. Net sales fall from $977K in September 2017 to $285K in January 2018, which looks like lost customers. But orders went up in the same period, from 1,640 to 2,037 a month. From 3 October 2017 every order has one line instead of about three, and the products are different. The dataset doesn't say why. I kept those months, added a note on the chart, and left out year-on-year comparisons because they would mislead.

## Insights

First Class takes two days on every shipped line, but the promise is one. Second Class is no faster than Standard Class, although it promises half the time.

The late share stays between 55% and 59% every month, and between 56.8% and 57.7% in every market. This has been going on for three years.

18.7% of the lines were sold at a loss. They lost $3.71M, while total profit was $3.81M. Discounts don't explain it, because the margin is between 11.7% and 12.8% in every discount band.

All 7,754 cancelled or suspected-fraud lines were paid by transfer. That is 15.5% of all transfer lines, worth $1.41M.

## Business impact

These are estimates from the data. Nothing has been tested in a real company.

If First Class promised two days, on-time delivery would rise from 43% to 58%. If Second Class promised four days as well, it would be 66%. This makes the promise honest, but parcels would not move faster, and some customers may not accept the longer time. Finding the lost day in First Class would give the same 58% and keep the one-day promise.

Second Class carries $6.2M of net sales. If customers pay more for it, they pay for speed they don't get, so I would look at that service before adding capacity anywhere else.

Every 10% cut in the losses on loss-making lines would add about $371K to profit over the period. The first step is to compare price and purchase cost on those lines. Purchase cost is not in this dataset.

Checking transfer payments before picking would put the control where all $1.41M of the cancelled and suspected-fraud value sits.

## Limits

The 95% on-time target is my assumption, because the dataset has none. DataCo is a made-up company, and its delays are spread more evenly than I would expect in a real warehouse. There is no data on stock, suppliers, carriers or freight cost, so the report shows which mode is late but not what happens inside it. About half of the orders still have an open status, even from 2015, so that number is not a real backlog.
