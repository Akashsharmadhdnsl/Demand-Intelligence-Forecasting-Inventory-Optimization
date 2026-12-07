# Which forecast should a store trust?

*A plain-language guide to this project. No technical background needed.*

**Try it yourself:** [Interactive demo](YOUR_DEMO_URL)  
**Technical version:** [README.md](README.md)

---

## What is this?

Every store has to decide how much stock to order **before** it knows what customers will buy. This project tests which forecasting method gives the best ordering decision, and when you can trust it.

It is a comparison, not a single tool. I tested six ways of predicting sales on two real retail datasets and measured one thing: **how much money each method saves or loses.**

## The problem in one picture

| If the store orders... | What happens |
|---|---|
| **Too much** | Food spoils, cash is tied up in unsold stock |
| **Too little** | Shelves run empty, customers leave, sales are lost |

Running out costs more than having a little extra. In this project, a missed sale is treated as **9 times** more costly than a leftover unit. This ratio is an assumption, not data from a real store.

## What was tested

Six ways to decide next week's order:

| Method | In simple words |
|---|---|
| **Repeat last week** | Order what sold last week. This is the baseline: any method must beat it to be worth using |
| **ETS** | A classic method that learns each product's weekly pattern |
| **Croston and TSB** | Methods built for products that sell in occasional bursts |
| **LightGBM** | A machine-learning model trained on many products at once |
| **Chronos** | A pretrained AI forecasting model, used with no extra training |

They were tested on:
- **Walmart sales** (5 years of daily data)
- **Fresh food sales** (90 days, where items often sell out)
- **Made-up stress tests** (sudden shocks, many zero-sale days, messy data) to see where each method breaks

Products were sorted into four types: **steady sellers**, **up-and-down sellers**, **occasional sellers** and **rare big sales**. The best method is different for each type.

## How it works

1. Each method predicts future sales for hundreds of products.
2. Each prediction is turned into an order, with a safety buffer sized from how wrong the method was in the past.
3. The order is compared against what really sold, and the cost of lost sales and leftover stock is added up.
4. Every method is compared with "repeat last week" to see whether it is actually worth using.
5. Each method also gives a **range** ("we are 90% sure demand will be between X and Y"), and I checked whether that range can be trusted.

## What I found

- **A fancier method is not always better.** In several product types, nothing beat simply repeating last week's order.
- **Where a method did win, it saved 4% to 11%** of inventory cost.
- **The most accurate forecast was not always the cheapest to run a store with.** A method can look good on average but make a few big mistakes, and those mistakes cost the most.
- **The best method depends on the product.** Steady, bursty and unpredictable products each need a different approach.
- **The pretrained AI model (Chronos) had a clear weakness.** On products that often sell nothing, it predicts close to zero, which would leave shelves empty.
- **Confidence ranges are only reliable when built from enough history.** Using one unusual week made the ranges too narrow, and the store would have run out more often than planned.

## How this helps

| If you are a... | This project helps you... |
|---|---|
| **Store or category manager** | Know which forecasting approach to use for which products, instead of one method for everything |
| **Supply chain or inventory planner** | Set safety stock from measured error, and check whether you are hitting your target service level |
| **Business leader** | See whether a new AI forecasting tool is worth paying for, or whether a simple approach is already as good |
| **Data team** | Reuse a fair way to compare forecasting methods before choosing one |

## Why this kind of work matters

- **Forecasts drive real money.** Ordering decisions affect waste, lost sales and cash tied up in stock. Fresh food makes this sharper, because unsold stock spoils.
- **New AI tools are often adopted without a fair test.** A tool that looks impressive may not beat a simple baseline. Testing before adopting avoids paying for something that does not help.
- **Accuracy alone can mislead.** A forecast should be judged by the decision it leads to and what that decision costs.
- **A single number hides risk.** Knowing how uncertain a forecast is lets a planner choose how much safety stock to hold.
- **Being honest about limits builds trust.** A result that says "nothing beat the baseline here" is more useful than a claim that a model always wins.

## What to keep in mind

- The 9:1 cost ratio is an **assumption**, not real store data.
- Sales records miss customers who found the shelf empty, so the true cost of running out is **understated**.
- The fresh food data has only **3 test weeks**, so real uncertainty is larger than the ranges shown.
- The Walmart data may have been seen by the AI model during its training, which could make that model look better than it is.
- The stress-test data was **written by me**. It shows where methods break, not how they will perform in a real store.

## What is next

Testing more AI forecasting models, adjusting forecasts across store and region levels, and testing how much history each method needs.

---

*Built by Akash Sharma, Data Scientist.*
