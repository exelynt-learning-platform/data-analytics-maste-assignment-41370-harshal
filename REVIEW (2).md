# Data Cleaning Assignment Review

## 1. Workbook contents

The workbook `data-cleaning.xlsx` contains four worksheets:

- **Raw_Data** – the original messy source dataset with 60 records, including five repeated full-row records, inconsistent text, nonprinting characters, and blank cells.
- **Cleaned_Data** – the 55 unique records after cleaning. Text and missing-value corrections are formula-driven.
- **Cleaning_Summary** – row counts, missing-value counts, cleaning rules, total units, and total cleaned sales.
- **Lists** – allowed values used by the dropdown validation rules.

The dataset is synthetic and was created for this exercise. It contains more than the required 50 rows.

## 2. Before-and-after row count

| Measure | Rows |
|---|---:|
| Raw records before cleaning | 60 |
| Exact duplicate records removed | 5 |
| Unique records after cleaning | 55 |

Five exact repeated full-row records were removed by retaining the first occurrence of each record. For example, Order ID **2003** appears in `Raw_Data` row 4 and again in row 57 with the same values. The first occurrence was retained in `Cleaned_Data`; the repeated copy was excluded.

## 3. Missing-value results

| Field | Blank cells in raw data | Cleaning action | Blank cells after cleaning |
|---|---:|---|---:|
| Customer | 2 | Replaced with `Unknown Customer` | 0 |
| City | 2 | Replaced with `Not Provided` | 0 |
| Category | 2 | Replaced with `Uncategorized` | 0 |
| Quantity | 2 | Replaced with the median of the 55 unique records (4) | 0 |
| Unit Price | 2 | Replaced with the median of the 55 unique records ($59.00) | 0 |
| **Total across the five key fields** | **10** | **All blanks handled** | **0** |

Examples:
- Order ID **2006** had a blank Customer value; it became `Unknown Customer`.
- Order ID **2008** had a blank City value; it became `Not Provided`.
- Order ID **2004** had a blank Category value; it became `Uncategorized`.
- Order ID **2014** had a blank Quantity; it was filled with the median quantity, **4**.
- Order ID **2010** had a blank Unit Price; it was filled with the median unit price, **$59.00**.

The numeric medians are calculated from the unique source records in `Raw_Data` rows 2–56, not from the duplicate rows. This prevents repeated records from changing the imputation values.

## 4. Text-cleaning examples

The Cleaned_Data formulas use `CLEAN`, `TRIM`, and `PROPER` together:
- `CLEAN` removes nonprinting characters such as tabs and line breaks.
- `TRIM` removes leading and trailing spaces and reduces repeated spaces between words.
- `PROPER` standardizes capitalization to title case.

| Field | Raw value | Cleaned value |
|---|---|---|
| Customer, Order ID 2004 | `  Priya Nair  ` | `Priya Nair` |
| City, Order ID 2004 | `\tBENGALURU ` | `Bengaluru` |
| Customer, Order ID 2007 | `vivaan patel  ` | `Vivaan Patel` |
| Customer, Order ID 2012 | Line break + ` diya kapoor ` + tab | `Diya Kapoor` |

## 5. Data validation

Dropdown validation was applied to the cleaned dataset so future edits use consistent values:

| Range | Allowed values |
|---|---|
| `Cleaned_Data!D2:D56` (Category) | Electronics, Home, Books, Stationery, Accessories, Uncategorized |
| `Cleaned_Data!I2:I56` (Review Status) | Approved, Needs Review |

This reduces spelling differences and inconsistent category or review-status entries.

## 6. Key results after cleaning

| Result | Value |
|---|---:|
| Unique cleaned records | 55 |
| Total cleaned units | 212 |
| Total cleaned sales | $13,034.50 |
| Remaining blanks in Customer, City, Category, Quantity, Unit Price | 0 |

Category counts in the cleaned dataset:

| Category | Records |
|---|---:|
| Electronics | 11 |
| Home | 11 |
| Books | 11 |
| Stationery | 10 |
| Accessories | 10 |
| Uncategorized | 2 |
| **Total** | **55** |

## 7. Every distinct formula pattern used

The following formulas are copied as text exactly as entered in the first data row. Each row-relative formula pattern was applied down through row 56 of `Cleaned_Data`; Excel adjusts the row references for each record.

### Cleaned_Data formulas

**A2** – copy the Order ID from the raw data:
```excel
=Raw_Data!A2
```

**B2** – clean the Customer text, standardize capitalization, and supply a label when blank:
```excel
=IF(LEN(TRIM(CLEAN(Raw_Data!B2)))=0,"Unknown Customer",PROPER(TRIM(CLEAN(Raw_Data!B2))))
```

**C2** – clean the City text, standardize capitalization, and supply a label when blank:
```excel
=IF(LEN(TRIM(CLEAN(Raw_Data!C2)))=0,"Not Provided",PROPER(TRIM(CLEAN(Raw_Data!C2))))
```

**D2** – clean the Category text, standardize capitalization, and supply a label when blank:
```excel
=IF(LEN(TRIM(CLEAN(Raw_Data!D2)))=0,"Uncategorized",PROPER(TRIM(CLEAN(Raw_Data!D2))))
```

**E2** – replace a missing Quantity with the median of the 55 unique raw records:
```excel
=IF(Raw_Data!E2="",MEDIAN(Raw_Data!E$2:E$56),Raw_Data!E2)
```

**F2** – replace a missing Unit Price with the median of the 55 unique raw records:
```excel
=IF(Raw_Data!F2="",MEDIAN(Raw_Data!F$2:F$56),Raw_Data!F2)
```

**G2** – copy the Order Date from the raw data:
```excel
=Raw_Data!G2
```

**H2** – calculate Line Total:
```excel
=E2*F2
```

### Cleaning_Summary formulas

**B4** – count raw records:
```excel
=COUNTA(Raw_Data!A2:A61)
```

**B5** – calculate the number of duplicate records removed:
```excel
=COUNTA(Raw_Data!A2:A61)-COUNTA(Cleaned_Data!A2:A56)
```

**B6** – count cleaned unique records:
```excel
=COUNTA(Cleaned_Data!A2:A56)
```

**B7** – count missing Customer values in the raw data:
```excel
=COUNTBLANK(Raw_Data!B2:B61)
```

**B8** – count missing City values in the raw data:
```excel
=COUNTBLANK(Raw_Data!C2:C61)
```

**B9** – count missing Category values in the raw data:
```excel
=COUNTBLANK(Raw_Data!D2:D61)
```

**B10** – count missing Quantity values in the raw data:
```excel
=COUNTBLANK(Raw_Data!E2:E61)
```

**B11** – count missing Unit Price values in the raw data:
```excel
=COUNTBLANK(Raw_Data!F2:F61)
```

**B12** – count remaining blanks across the five key cleaned fields:
```excel
=COUNTBLANK(Cleaned_Data!B2:B56)+COUNTBLANK(Cleaned_Data!C2:C56)+COUNTBLANK(Cleaned_Data!D2:D56)+COUNTBLANK(Cleaned_Data!E2:E56)+COUNTBLANK(Cleaned_Data!F2:F56)
```

**B24** – calculate total cleaned sales:
```excel
=SUM(Cleaned_Data!H2:H56)
```

**B25** – calculate total cleaned units:
```excel
=SUM(Cleaned_Data!E2:E56)
```

Duplicate removal and dropdown validation are data-cleaning operations rather than worksheet formulas. The formulas above cover every distinct formula pattern used in the workbook.

## 8. Explanation of the cleaning process

1. **Remove duplicates:** Compared complete records and retained one copy of each exact row. Five repeated records were excluded, reducing the row count from 60 to 55.
2. **Fix inconsistent text:** Used `CLEAN` to remove nonprinting characters, `TRIM` to remove extra spaces, and `PROPER` to make capitalization consistent.
3. **Handle missing text:** Replaced blank customer, city, and category cells with clear labels rather than leaving them empty.
4. **Handle missing numbers:** Replaced blank Quantity and Unit Price values with the respective medians calculated from the 55 unique records.
5. **Add data validation:** Added dropdown lists for Category and Review Status to help prevent inconsistent future entries.
6. **Calculate Line Total:** Multiplied cleaned Quantity by cleaned Unit Price for every retained record.

The cleaned worksheet has 55 unique records and no remaining blanks in the five key fields checked above.
