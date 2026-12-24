# Excel Basics — Review Notes

## 1. Workbook contents

The workbook `excel-basics.xlsx` contains two worksheets:

- `Sales_Data`: a sample sales dataset with 10 transaction rows, a formula-driven Total Sales column, and a small sales summary.
- `Excel_Guide`: a description of the Ribbon, Formula Bar, and Sheet Tabs.

The sample data is fictional and is included only for Excel practice.

## 2. Major Excel components

| Component | Where to find it | Purpose |
|---|---|---|
| Ribbon | Across the top of Excel, below the title bar; contains tabs such as Home, Insert, Formulas, Data, and Review | Provides commands arranged into tabs and groups for editing, formatting, formulas, and data tasks. |
| Formula Bar | Below the Ribbon and above the worksheet grid | Displays the active cell's value or formula and allows the user to view or edit it. |
| Sheet Tabs | Along the bottom of the workbook window | Allow the user to switch between worksheets, add sheets, rename them, and organize the workbook. |

In this workbook, the sheet tabs are `Sales_Data` and `Excel_Guide`.

## 3. Sample dataset

The `Sales_Data` worksheet contains 10 sample orders with these fields: Order ID, Order Date, Product, Category, Region, Quantity, Unit Price, and Total Sales.

## 4. Formulas used (copied as text)

### Total Sales per order

The formula entered in `H5` and filled down through `H14` is:

```excel
=F5*G5
```

The resulting row formulas are:

```excel
H5:  =F5*G5
H6:  =F6*G6
H7:  =F7*G7
H8:  =F8*G8
H9:  =F9*G9
H10: =F10*G10
H11: =F11*G11
H12: =F12*G12
H13: =F13*G13
H14: =F14*G14
```

### Summary formulas

```excel
K5: =SUM(H5:H14)
K6: =SUM(F5:F14)
K7: =AVERAGE(H5:H14)
K8: =MAX(H5:H14)
K9: =COUNT(H5:H14)
```

## 5. Key results

| Metric | Formula | Result |
|---|---|---:|
| Total Revenue | `=SUM(H5:H14)` | ₹220,850.00 |
| Units Sold | `=SUM(F5:F14)` | 33 |
| Average Order Value | `=AVERAGE(H5:H14)` | ₹22,085.00 |
| Largest Order | `=MAX(H5:H14)` | ₹110,000.00 |
| Number of Orders | `=COUNT(H5:H14)` | 10 |

### Result explanations

- **Total Revenue:** Adds the Total Sales values for all 10 orders.
- **Units Sold:** Adds the quantities from all 10 orders.
- **Average Order Value:** Calculates the average Total Sales amount per order.
- **Largest Order:** Returns the highest single-order sales amount.
- **Number of Orders:** Counts the numeric Total Sales entries, giving the number of orders.

## 6. Basic formatting applied

- Used bold text for the main title, column headings, and summary labels.
- Applied borders to the dataset and summary area to separate the cells clearly.
- Applied Indian Rupee currency number formatting to Unit Price, Total Sales, and monetary summary results.
- Applied a date format to the Order Date column.
- Used header fills, readable column widths, and frozen header rows for easier navigation.

## 7. Keyboard shortcuts — practice list

Use these Windows Excel shortcuts while opening and reviewing `excel-basics.xlsx`. The workbook does not record physical key presses, so practise each shortcut in Excel before marking it as used for submission.

| # | Key combination | Action | Practised |
|---:|---|---|:---:|
| 1 | `Ctrl + S` | Save the workbook | [ ] |
| 2 | `Ctrl + C` | Copy the selected cell or range | [ ] |
| 3 | `Ctrl + V` | Paste copied content | [ ] |
| 4 | `Ctrl + Z` | Undo the last action | [ ] |
| 5 | `Ctrl + B` | Apply or remove bold formatting | [ ] |
| 6 | `Ctrl + 1` | Open the Format Cells dialog | [ ] |
| 7 | `Ctrl + Shift + $` | Apply the Currency number format | [ ] |
| 8 | `Ctrl + Home` | Move to the beginning of the worksheet (cell A1) | [ ] |
| 9 | `Ctrl + Arrow key` | Move to the edge of the current contiguous data region in that direction | [ ] |
| 10 | `Ctrl + Page Down` | Move to the next worksheet tab | [ ] |
| 11 | `Ctrl + Page Up` | Move to the previous worksheet tab | [ ] |
| 12 | `F2` | Edit the active cell | [ ] |
