# 🥉🥈🥇 Fabric Medallion Sample Data

![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-117865?logo=microsoft&logoColor=white) ![CSV](https://img.shields.io/badge/data-CSV-lightgrey)

Sample sales order files (2019–2021) for practising the **medallion architecture** (bronze → silver → gold) in a **Microsoft Fabric lakehouse**.

## 📦 Files
| File | Contents |
|---|---|
| `2019.csv` | Sales orders for 2019 |
| `2020.csv` | Sales orders for 2020 |
| `2021.csv` | Sales orders for 2021 |

The files have **no header row**. Columns, in order:

`SalesOrderNumber, SalesOrderLineNumber, OrderDate, CustomerName, Email, Item, Quantity, UnitPrice, Tax`

Example row:
```
SO43701,1,2019-07-01,Christy Zhu,christy12@adventure-works.com,"Mountain-100 Silver, 44",1,3399.99,271.9992
```
*(Fictional Adventure Works sample data – no real customers.)*

## 🧭 How to use in Fabric
1. Create a lakehouse and upload the three files to **Files/bronze**.
2. **Bronze → Silver:** load with a notebook, add column names, fix data types, remove duplicates, and save as a Delta table.
3. **Silver → Gold:** build a star schema (dimension tables for date, customer and product, plus a sales fact table).
4. Build a **Power BI** report on the gold tables.

## 👤 Author
**Akshay Tondak** · [LinkedIn](https://www.linkedin.com/in/akshay-tondak)
