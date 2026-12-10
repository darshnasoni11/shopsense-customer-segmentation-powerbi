# DAX reference: ShopSense Customer Segmentation

All objects used in the report. Create each one separately (one measure, column or table per formula).

## Tables

```DAX
Calendar = CALENDAR(MIN(Superstore[Order Date]), MAX(Superstore[Order Date]))
```

```DAX
Customers =
SUMMARIZE(Superstore, Superstore[Customer ID], Superstore[Customer Name])
```

## Calendar columns

```DAX
Year = YEAR('Calendar'[Date])
```

```DAX
Month Num = MONTH('Calendar'[Date])
```

```DAX
Month = FORMAT('Calendar'[Date], "MMM")
```

`Month` is sorted by `Month Num`.

## Customers columns (RFM)

```DAX
Frequency = CALCULATE(DISTINCTCOUNT(Superstore[Order ID]))
```

```DAX
Monetary = CALCULATE(SUM(Superstore[Sales]))
```

```DAX
Last Order = CALCULATE(MAX(Superstore[Order Date]))
```

```DAX
Recency Days =
DATEDIFF(
    Customers[Last Order],
    CALCULATE(MAX(Superstore[Order Date]), ALL(Superstore)) + 1,
    DAY
)
```

```DAX
RFM Segment =
SWITCH(
    TRUE(),
    Customers[Recency Days] <= 90 && Customers[Frequency] >= 7, "Champions",
    Customers[Frequency] >= 6, "Loyal",
    Customers[Recency Days] <= 90, "Potential",
    Customers[Recency Days] > 365, "Lost",
    "At Risk"
)
```

## Core measures

```DAX
Total Orders = DISTINCTCOUNT(Superstore[Order ID])
```

```DAX
Total Revenue = SUM(Superstore[Sales])
```

```DAX
Total Customers = DISTINCTCOUNT(Superstore[Customer ID])
```

```DAX
Profit Margin % = DIVIDE(SUM(Superstore[Profit]), SUM(Superstore[Sales]))
```

```DAX
Avg Order Value = DIVIDE([Total Revenue], [Total Orders])
```

```DAX
Avg Revenue per Customer = DIVIDE([Total Revenue], [Total Customers])
```

## Month-over-month measures

```DAX
Orders MoM % =
VAR prev = CALCULATE([Total Orders], DATEADD('Calendar'[Date], -1, MONTH))
RETURN DIVIDE([Total Orders] - prev, prev)
```

```DAX
Revenue MoM % =
VAR prev = CALCULATE([Total Revenue], DATEADD('Calendar'[Date], -1, MONTH))
RETURN DIVIDE([Total Revenue] - prev, prev)
```

```DAX
Customers MoM % =
VAR prev = CALCULATE([Total Customers], DATEADD('Calendar'[Date], -1, MONTH))
RETURN DIVIDE([Total Customers] - prev, prev)
```

```DAX
Margin Change (pts) =
VAR prev = CALCULATE([Profit Margin %], DATEADD('Calendar'[Date], -1, MONTH))
RETURN [Profit Margin %] - prev
```

## Relationships

- `Calendar[Date]` to `Superstore[Order Date]` (one to many, single direction)
- `Customers[Customer ID]` to `Superstore[Customer ID]` (one to many, single direction)
