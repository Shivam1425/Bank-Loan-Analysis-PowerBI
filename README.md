# Bank Loan Analysis Dashboard (Credit Risk & Lending Operations)

I built this Power BI dashboard to analyze bank loan applications, repayment tracking, and credit risk metrics. The goal was to simulate a real-world scenario where finance teams and credit risk managers need to monitor the overall health of their lending portfolio.

Unlike my E-Commerce project (which uses a multi-table Star Schema), this project uses a single large flat table (`financial_loan.csv` with 38,576 rows and 24 columns). This allowed me to focus heavily on writing complex DAX measures—especially time-intelligence functions—to calculate Month-over-Month (MoM) trends.

---

## 🎯 The Business Questions Addressed
I wanted this dashboard to answer critical operational questions:
1.  **Lending Volume:** How much money are we lending out month-over-month?
2.  **Repayment Tracking:** Are we successfully recovering the funded capital?
3.  **Risk Analysis:** What percentage of our loans are defaulting (Charged Off), and what is the exact financial loss?
4.  **Borrower Demographics:** How does loan performance change based on credit grade, employment length, homeownership status, and loan intent?

---

## 📊 Core DAX Calculations

Here are some of the key DAX measures I built to track KPIs and growth:

*   **Total Loan Applications:**
    ```dax
    Total_Applications = COUNT(financial_loan[id])
    ```
*   **Total Funded Amount:**
    ```dax
    Total_Funded_Amount = SUM(financial_loan[loan_amount])
    ```
*   **Total Received Amount (Repayments):**
    ```dax
    Total_Amount_Received = SUM(financial_loan[total_payment])
    ```
*   **Good Loans vs. Bad Loans (Risk Classification):**
    I classified "Fully Paid" and "Current" status as Good Loans, and "Charged Off" as Bad Loans:
    ```dax
    Good_Loan_Applications = CALCULATE([Total_Applications], financial_loan[loan_status] IN {"Fully Paid", "Current"})
    Bad_Loan_Applications = CALCULATE([Total_Applications], financial_loan[loan_status] = "Charged Off")
    ```
*   **Time-Intelligence (MTD & MoM Growth):**
    I used Month-to-Date (MTD) and Previous Month-to-Date (PMTD) measures to dynamically track monthly percentage growth for all major KPIs.

---

## 🖥️ Dashboard Structure

The report is split into three functional tabs:

1.  **Summary Page:** A high-level executive dashboard showing core KPIs (Applications, Funded Amount, Received Amount, Interest Rates) with MoM growth rates. It also includes visual indicators comparing Good Loans vs. Bad Loans.

    ![Summary Page](Screenshots/Screenshot%202026-06-20%20224822.png)

2.  **Overview Page:** Visualizes loan performance across different dimensions, such as borrower employment duration, homeownership status, credit grades, and loan purpose.

    ![Overview Page](Screenshots/Screenshot%202026-06-20%20224850.png)

3.  **Details Page:** A granular data table with search filters to lookup individual member records and export raw details.

    ![Details Page](Screenshots/Screenshot%202026-06-20%20224919.png)


---

## 🧠 Roadblocks & What I Learned

During this project, I ran into a couple of key learning challenges:

*   **Handling Text Dates:** The date columns in the raw CSV were loaded as strings formatted with hyphens (e.g., `11-02-2021`). Power BI could not recognize them as date fields. I had to use Power Query to transform these columns into proper Date types before I could build any time-intelligence metrics.
*   **DAX MoM Filters:** Calculating Month-over-Month growth was tricky because the measures needed to calculate correctly even when dynamic slicers (like state or grade) were active. I had to pay close attention to filter contexts to ensure the MTD/PMTD logic didn't break.

---

## ⚙️ How to Run This Locally

Because Power BI hardcodes file paths from my local machine, you will see a Data Source Error when you open the file. Here is the quick fix:

1.  Open **Power BI Desktop**.
2.  Open `BANK LOAN Analysis.pbix` in this directory.
3.  Go to the Home tab, click the arrow under **Transform Data**, and select **Data source settings**.
4.  Select `financial_loan.csv` from the list, click **Change Source...**, click **Browse**, and select the CSV file from your local `Bank_Loan_Analysis/` folder.
5.  Click **Close** and then **Apply Changes**—the dashboard will load immediately!
