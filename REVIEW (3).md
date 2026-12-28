# Data Cleaning Review — Cleaning a Raw Dataset

## Dataset overview

- **Dataset:** Synthetic customer orders dataset created for this assignment.
- **Size before cleaning:** 60 data rows and 9 columns (header excluded from row count).
- **Columns:** Customer ID, Customer Name, Email, City, Category, Order Date, Quantity, Unit Price, Order Status.
- **Intentional data-quality issues:** Duplicate customer IDs/records, blank cells, leading and trailing spaces, repeated spaces, tabs and line breaks, inconsistent capitalization, and inconsistent email capitalization.
- **Workbook sheets:** `Raw_Data` keeps the original data; `Cleaned_Data` contains the cleaned 54 records; `Formula_Demo` lists the Excel formulas as readable text.

## Before / after row count

| Measure | Rows |
|---|---:|
| Raw data rows before cleaning | 60 |
| Duplicate records removed | 6 |
| Cleaned data rows after cleaning | 54 |

**Duplicate rule:** `Customer ID` was treated as the unique key. The first occurrence was retained and each later occurrence of the same ID was removed. For example, `C001` appeared twice in the raw data; one record remains in `Cleaned_Data`.

## Missing values found in the raw data

| Column | Missing cells |
|---|---:|
| Customer ID | 0 |
| Customer Name | 2 |
| Email | 1 |
| City | 2 |
| Category | 1 |
| Order Date | 1 |
| Quantity | 1 |
| Unit Price | 1 |
| Order Status | 1 |

## Cleaning steps performed

1. **Removed duplicate records.** Checked `Customer ID`, kept the first occurrence, and removed the six later repeated records. This reduced the row count from 60 to 54. Example: the repeated `C001` record was removed from the later occurrence.

2. **Standardized capitalization.** Applied Proper Case to customer names, cities, categories, and order statuses. Converted email addresses to lowercase. Examples: customer `C003` changed from `  PRIYA PATEL  ` to `Priya Patel`; city for `C005` changed from `  mumbai ` to `Mumbai`; category for `C006` changed from `ELECTRONICS ` to `Electronics`; status for `C002` changed from `completed ` to `Completed`.

3. **Removed extra spaces with TRIM.** Removed leading and trailing spaces and reduced repeated ordinary spaces to single spaces. Example: `  mumbai ` became `Mumbai` after trimming and capitalization.

4. **Removed non-printing characters with CLEAN.** Removed tabs and line breaks from text fields, then trimmed the result. Example: the raw email for `C015` contained a line break after the `@`; the cleaned email is `pooja.desai15@example.com`.

5. **Handled missing text values.** Replaced a blank customer name with `Unknown`; blank email and city with `Not provided`; blank category with `Uncategorized`; and blank status with `Pending`. Example: the blank customer name for `C004` became `Unknown`.

6. **Handled missing numeric values and date.** Replaced the one blank Quantity with the column median of `4`; replaced the one blank Unit Price with the column median of `₹2,982.36`; and replaced the one blank Order Date with the documented placeholder date `2025-06-30`. Median imputation was selected for numeric fields because it is less affected by extreme values than the mean. The placeholder date is disclosed rather than presented as an observed date.

7. **Applied data validation to `Cleaned_Data`.** Added these rules to prevent invalid future entries:

   | Field / range | Validation rule |
   |---|---|
   | Category (`E2:E55`) | Dropdown: Electronics, Furniture, Clothing, Grocery, Stationery, Uncategorized |
   | Order Status (`I2:I55`) | Dropdown: Completed, Pending, Cancelled |
   | Quantity (`G2:G55`) | Whole number from 1 to 1000 |
   | Unit Price (`H2:H55`) | Decimal greater than or equal to 0 |
   | Order Date (`F2:F55`) | Date from 2024-01-01 through 2026-12-31 |

## Formula inventory — formulas copied as text

The same copy-ready examples are listed in the workbook's `Formula_Demo` sheet. Each example below refers to row 2 of `Raw_Data`; fill the formula down to apply it to subsequent rows. These formulas document how the transformations can be reproduced in Excel. The final cleaned table is stored as values so that it displays consistently in spreadsheet applications.

| Purpose | Excel formula (text) |
|---|---|
| Remove extra spaces | `=TRIM('Raw_Data'!B2)` |
| Remove non-printing characters | `=CLEAN('Raw_Data'!B2)` |
| Clean and standardize customer name; fill blanks | `=IF(TRIM(CLEAN('Raw_Data'!B2))="","Unknown",PROPER(TRIM(CLEAN('Raw_Data'!B2))))` |
| Clean and standardize email; fill blanks | `=IF(TRIM(CLEAN('Raw_Data'!C2))="","Not provided",LOWER(TRIM(CLEAN('Raw_Data'!C2))))` |
| Clean and standardize city; fill blanks | `=IF(TRIM(CLEAN('Raw_Data'!D2))="","Not provided",PROPER(TRIM(CLEAN('Raw_Data'!D2))))` |
| Clean and standardize category; fill blanks | `=IF(TRIM(CLEAN('Raw_Data'!E2))="","Uncategorized",PROPER(TRIM(CLEAN('Raw_Data'!E2))))` |
| Fill blank order date | `=IF('Raw_Data'!F2="",DATE(2025,6,30),'Raw_Data'!F2)` |
| Fill blank quantity with median | `=IF('Raw_Data'!G2="",MEDIAN('Raw_Data'!$G$2:$G$61),'Raw_Data'!G2)` |
| Fill blank unit price with median | `=IF('Raw_Data'!H2="",MEDIAN('Raw_Data'!$H$2:$H$61),'Raw_Data'!H2)` |
| Clean and fill order status | `=IF(TRIM(CLEAN('Raw_Data'!I2))="","Pending",PROPER(TRIM(CLEAN('Raw_Data'!I2))))` |
| Flag duplicate customer IDs | `=IF(COUNTIF('Raw_Data'!$A$2:A2,A2)>1,"Duplicate","Keep")` |

## Key results

| Result | Value |
|---|---:|
| Raw data rows | 60 |
| Cleaned rows / unique customer IDs | 54 |
| Duplicate records removed | 6 |
| Missing customer names filled | 2 |
| Missing emails filled | 1 |
| Missing cities filled | 2 |
| Missing categories filled | 1 |
| Missing order dates filled | 1 |
| Missing quantities filled | 1 |
| Missing unit prices filled | 1 |
| Missing order statuses filled | 1 |

## Examples of each fix

| Issue | Before | After |
|---|---|---|
| Duplicate record | Second occurrence of customer ID `C001` | Later duplicate removed; one `C001` remains |
| Extra spaces and capitalization | `  mumbai ` | `Mumbai` |
| All-caps customer name | `  PRIYA PATEL  ` | `Priya Patel` |
| Inconsistent category capitalization | `ELECTRONICS ` | `Electronics` |
| Inconsistent status capitalization | `completed ` | `Completed` |
| Line break / non-printing character | `C015` email had a line break after `@` | `pooja.desai15@example.com` |
| Missing customer name | Blank for `C004` | `Unknown` |
| Missing email | Blank | `Not provided` |
| Missing city | Blank | `Not provided` |
| Missing category | Blank | `Uncategorized` |
| Missing quantity | Blank | `4` (median) |
| Missing unit price | Blank | `₹2,982.36` (median) |
| Missing order date | Blank | `2025-06-30` (documented placeholder) |
| Missing order status | Blank | `Pending` |

## Final notes

- `Raw_Data` is preserved so the reviewer can compare the original and cleaned records.
- `Cleaned_Data` contains the 54 unique records after duplicate removal, text standardization, and missing-value treatment.
- The formulas are copied as text in this file and in `Formula_Demo`, so the reviewer can read them without opening or calculating the workbook.
- Data validation is applied to the corresponding fields in `Cleaned_Data`.
