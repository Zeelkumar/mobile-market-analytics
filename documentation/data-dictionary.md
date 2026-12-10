# Data dictionary

Source named in Assignment 2: MobileMarket_4sheets_for_PowerBI.xlsx. The following fields and relationships are documented in that report; the full source workbook schema and cardinality were not independently verified.

| Table | Documented fields | Purpose |
|---|---|---|
| Fact_Sales | SaleID, ProductID, Brand, Model, CountryCode, Quarter, Channel, UnitsSold, UnitPrice, Revenue, Has5G, CustomerRating | Sales facts and KPIs |
| Dim_Product | ProductID, Brand, Model, LaunchDate, LaunchQuarter, BasePrice; RAM, storage, camera, battery, display size, refresh rate, OS, category | Product attributes |
| Dim_Country | CountryCode, CountryName, Region, Currency | Geographic analysis |
| Dim_Date | Year, Quarter, Month, week flags | Time analysis |

Documented conceptual relationships: Fact_Sales to Dim_Product by ProductID, to Dim_Country by CountryCode, and to Dim_Date by Quarter/DateKey (exact time key requires verification). The report describes a calculated PriceBand column for Budget, Mid, Premium and Ultra segments; thresholds were not provided.
