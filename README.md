# Online Orders — Data Cleaning & Visualization Workflow

Cleaned and analyzed `online_orders_raw.csv` (18 initial rows → **13 cleaned rows, 20 columns**), exported as `online_orders_cleaned.csv`.

## Workflow Summary

1. **Handling Missing Values**
   - Filled missing numeric values (`Quantity`, `Order_Amount_INR`) with the **median** (`2.0` and `₹5,400.00`, respectively) to avoid skew from high-value orders.
   - Filled missing `Category` and `Payment_Mode` entries with `"Unknown"` and dropped rows missing `Order_Date`.

2. **Removing Duplicates**
   - Removed 2 duplicate records based on `Order_ID` (`ORD101` and `ORD102`).

3. **Cleaning Text**
   - Stripped leading/trailing whitespace and standardized string columns to lowercase to prevent duplicate categories from spacing or casing differences.

4. **Handling Outliers**
   - Removed invalid quantities (`Quantity <= 0`, e.g., `-2` in `ORD105`).
   - Applied the IQR method (`Q1 - 1.5 * IQR` to `Q3 + 1.5 * IQR`) on `Order_Amount_INR`, removing extreme outliers such as `₹98,000.00` (`ORD104`) and `₹1,450,000.00` (`ORD107`).

5. **Converting Data Types**
   - Converted `Quantity` and `Order_Amount_INR` to numeric types.
   - Parsed `Order_Date` with `pd.to_datetime(..., format='mixed', dayfirst=True, errors='coerce')`, coercing invalid dates (`not_a_date`, `32-08-2026`) to `NaT` (2 missing dates remain).

6. **Encoding Categories**
   - Applied one-hot encoding (`pd.get_dummies(..., drop_first=True).astype(int)`) to `Category` and `Payment_Mode`, resulting in 7 category columns and 7 payment-mode columns (20 columns total).

## Visualizations

- **Bar Chart — Category Distribution:** Clothing leads (3 orders), followed by Books, Electronics, and Groceries (2 each), and Beauty, Home Decor, and Sports (1 each).<img width="933" height="742" alt="Screenshot 2026-12-17 192402" src="https://github.com/user-attachments/assets/2f9b8440-d2b4-4cc6-a986-4eefac8e86fb" />
- **Histogram — Order Amount Distribution:** Right-skewed distribution; 9 of 13 orders are below `₹6,580.00` (median: `₹5,400.00`, mean: `₹11,115.31`, pulled up by `₹42,000.00` and `₹54,999.00`).<img width="960" height="682" alt="Screenshot 2026-12-17 192537" src="https://github.com/user-attachments/assets/0c061fd7-d92f-4345-8596-18c0c13b0508" />
- **Line Plot — Order Amount by Quantity:** Higher quantity does not equal a higher total—orders of 3–6 items range from `₹2,400.00` to `₹7,200.00`, while single-item orders reach `₹42,000.00` and `₹54,999.00`.<img width="981" height="682" alt="Screenshot 2026-12-17 192703" src="https://github.com/user-attachments/assets/d922ceaf-1128-4511-9cb9-ffed53f45314" />
- **Scatter Plot — Order Amount vs. Quantity by Payment Mode:** Most orders cluster at quantities 1–3 under `₹8,000.00`, with the highest-value orders occurring at `Quantity = 1.0`. Standardizing casing before one-hot encoding is noted as a future cleanup improvement (since `Payment_Mode_UPI` and `Payment_Mode_upi` appear separately). <img width="912" height="673" alt="Screenshot 2026-12-17 192807" src="https://github.com/user-attachments/assets/03191678-c2c4-4041-bbe9-c896b940ee0e" />


## Files
- `online_orders_cleaned.csv` — Final cleaned dataset (13 rows × 20 columns)
- Notebook / Python script (`.ipynb` / `.py`)
- Generated chart PNGs



