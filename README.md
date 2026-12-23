# Supply chain optimisation

A prototype that covers a supply chain from end to end: predict what will sell, sort products by importance, decide how much to keep and when to order, and plan the deliveries. I built it at Feynn Labs in summer 2024.

## How it works

```mermaid
flowchart LR
  Sales["Past sales<br/>and prices"] --> Demand["Predict demand<br/>XGBoost"]
  Sales --> Groups["Group products<br/>ABC by turnover"]
  Groups --> Stock["Safety stock<br/>and reorder point"]
  Demand -.-> Stock
  Stock --> Order["How often to order<br/>lowest total cost"]
  Order --> Routes["Plan the routes<br/>OR-Tools"]
```

Each step is its own notebook. The dotted line is how they are meant to connect: today each notebook reads its own data file.

## The notebooks

| Notebook | What it does | Result |
| --- | --- | --- |
| `Demand_Forecasting.ipynb` | Predicts daily sales from the date and past averages | Off by 5.6 units a day on average |
| `Product segmentation.ipynb` | Sorts 912 food products into A, B and C by turnover, and measures how much their demand jumps around | |
| `Inventory_Optimization.ipynb` | Safety stock, reorder point and order size for each product | |
| `Stocks procurement.ipynb` | Finds how often to restock 60 products, counting transport, capital and storage | Yearly cost from $63,207 to $29,127 on sample data |
| `Route optimization.ipynb` | Plans routes for several vehicles and depots, and draws them | Uses made-up locations |

The [project report](Utkarsh%20Gupta_Supply%20Chain%20Optimization.pdf) covers the business case and the reasoning.

## Good to know

- The demand model was tested on days picked at random, not on the most recent ones. Predicting the real future is harder, so expect a larger error.
- The cost saving compares with a simple starting guess, not with a real company's plan.

## Run it

Each notebook opens in Google Colab from the badge at its top. The data is not included. Demand forecasting uses a table of daily sales by store and item (`train.csv`, `test.csv`), and product segmentation uses the M5 files `sales_train_evaluation.csv`, `sell_prices.csv` and `calendar.csv`.

## Licence

[GPL-3.0](LICENSE)
