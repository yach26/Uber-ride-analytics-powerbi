# 🚖 Uber Ride Analytics Power BI Dashboard

Welcome to the **Uber Ride Analytics** project! This repository showcases an end-to-end Business Intelligence (BI) and Data Analytics project built using **Power BI Desktop**. It analyzes **150,000 simulated Uber ride bookings** in Bengaluru, India, to uncover key operational trends, cancellation reasons, customer/driver ratings, and financial metrics.

This is a comprehensive dashboard designed to answer critical business questions, optimize vehicle allocation, and reduce booking drop-offs.

---

## 📊 Key Insights & Analytics (Quick Summary)

Based on the statistical analysis of the dataset (`uber_cleaned.csv`), here are the headline numbers:

*   **Total Bookings Analyzed**: `150,000`
*   **Booking Success Rate**: `62.00%` (93,000 Completed Rides)
*   **Total Revenue Generated**: `$47,260,574.00`
*   **Average Ride Distance**: `24.64 KM`
*   **Most Preferred Vehicle Class**: **Auto** (24.95% of bookings)
*   **Primary Payment Mode**: **UPI** (`45,909` bookings)

---

## 📁 Repository Structure

*   📁 **[UBER_Dashboard.pbix](file:///c:/Users/Kailash%20Sharma/OneDrive/Desktop/Dashboard_1_UBER/UBER_Dashboard.pbix)**: The main interactive Power BI dashboard file.
*   📁 **[UBER_Dashboard.pdf](file:///c:/Users/Kailash%20Sharma/OneDrive/Desktop/Dashboard_1_UBER/UBER_Dashboard.pdf)**: A static PDF export of the dashboard sheets for quick previewing.
*   📁 **[uber_cleaned.csv](file:///c:/Users/Kailash%20Sharma/OneDrive/Desktop/Dashboard_1_UBER/uber_cleaned.csv)**: Cleaned, structured dataset used for building the dashboard (150,000 records).
*   📁 **[UBER_Dashboard.pbip](file:///c:/Users/Kailash%20Sharma/OneDrive/Desktop/Dashboard_1_UBER/UBER_Dashboard.pbip)**: Power BI project metadata file.
*   📁 **[uber-dashboard.ipynb](file:///c:/Users/Kailash%20Sharma/OneDrive/Desktop/Dashboard_1_UBER/uber-dashboard.ipynb)**: Data cleaning, analysis, and feature engineering notebook.
*   📁 **[uber-ml-ride-success.ipynb](file:///c:/Users/Kailash%20Sharma/OneDrive/Desktop/Dashboard_1_UBER/uber-ml-ride-success.ipynb)**: Predictive modeling experiments to classify whether a ride booking will succeed.

---

## 📈 Dashboard Breakdown

The dashboard is structured to analyze five major operational dimensions:

### 1. Booking & Status Breakdown
Analysis of booking states to spot drop-offs and operational inefficiencies:
*   **Completed**: `62.00%` (93,000)
*   **Cancelled by Driver**: `18.00%` (27,000)
*   **No Driver Found**: `7.00%` (10,500)
*   **Cancelled by Customer**: `7.00%` (10,500)
*   **Incomplete Rides**: `6.00%` (9,000)

### 2. Vehicle Performance Analysis
Understanding volume distribution and popularity of different ride products:
*   **Auto**: `37,419` bookings (24.95%) — *Market Leader*
*   **Go Mini**: `29,806` bookings (19.87%)
*   **Go Sedan**: `27,141` bookings (18.09%)
*   **Bike**: `22,517` bookings (15.01%)
*   **Premier Sedan**: `18,111` bookings (12.07%)
*   **eBike**: `10,557` bookings (7.04%)
*   **Uber XL**: `4,449` bookings (2.97%)

### 3. Payment Method Preferences
Customer payment choices:
*   **UPI**: `45,909` transactions
*   **Cash**: `25,367` transactions
*   **Uber Wallet**: `12,276` transactions
*   **Credit Card**: `10,209` transactions
*   **Debit Card**: `8,239` transactions

### 4. Cancellation Reason Deep Dive
To fix ride cancellations, we analyzed top-reported cancellation tags:
*   **Top Customer Cancellation Reasons**:
    1.  *Wrong Address* (2,362 cases)
    2.  *Change of plans* (2,353 cases)
    3.  *Driver not moving towards pickup location* (2,335 cases)
    4.  *Driver asked to cancel* (2,295 cases)
*   **Top Driver Cancellation Reasons**:
    1.  *Customer related issues* (6,837 cases)
    2.  *Customer was coughing/sick* (6,751 cases)
    3.  *Personal & Car related issues* (6,726 cases)
    4.  *More than permitted people in car* (6,686 cases)

---

## 🧹 Data Cleaning & Feature Engineering

In the notebook **[uber-dashboard.ipynb](file:///c:/Users/Kailash%20Sharma/OneDrive/Desktop/Dashboard_1_UBER/uber-dashboard.ipynb)**, we performed extensive data cleaning and prepared the raw ride booking records (`ncr_ride_bookings.csv`) for our Power BI semantic model:
1.  **Temporal Feature Engineering**: Converted the raw string `Date` and `Time` columns into standard datetime formats and extracted sub-dimensions: `Hour`, `Minute`, `Day`, `Month`, `Weekday`, and ISO `Week`.
2.  **Calculated Fields**:
    *   `Cancelled`: A binary flag (`1` for cancelled/incomplete, `0` for completed) to simplify cancellation volume analytics.
    *   `Revenue_per_KM`: Computed dynamically as `Booking Value / Ride Distance`.
    *   `Is_Weekend`: A binary flag identifying Saturday and Sunday.
    *   `Peak_Hour`: An operational flag identifying high-commute slots: **7:00 AM - 10:00 AM** and **5:00 PM - 9:00 PM** (17:00-21:00).
3.  **Data Quality Validation**: Filtered out duplication and checked completeness across rating and value distributions, writing the output to **`uber_cleaned.csv`**.

---

## 🤖 Machine Learning Experiments & Insights

In the notebook **[uber-ml-ride-success.ipynb](file:///c:/Users/Kailash%20Sharma/OneDrive/Desktop/Dashboard_1_UBER/uber-ml-ride-success.ipynb)**, we investigated whether we can predict `Ride_Success` (1 = Completed, 0 = Cancelled/Incomplete) using spatial, temporal, and operational features.

### 🧪 ML Model Performances
1.  **Logistic Regression**:
    *   *Accuracy*: `52.99%` (with balanced class weights)
    *   *F1-Score for Cancellations*: `0.45`
    *   *Outcome*: Performed slightly better than a random guess; struggled heavily to separate the classes due to linear constraints.
2.  **Random Forest (With Turn-Around Times)**:
    *   *Accuracy*: `95.11%`
    *   *ROC-AUC*: `0.9797`
    *   *Outcome*: Extremely high accuracy. However, feature importance showed that **`Avg CTAT`** (Customer Turn Around Time) and **`Avg VTAT`** (Vehicle Turn Around Time) made up **97.8%** of the model's split decisions.

### ⚠️ The Discovery: Target Leakage (Data Leakage)
*   **What is Target Leakage?** `Avg CTAT` and `Avg VTAT` represent the time elapsed for a vehicle to arrive and the customer to board. These are *post-booking* metrics. If a ride fails early (e.g., "No Driver Found"), these fields are missing. Filling missing values with the median created an artificial feature boundary. 
*   In a real-world predictive scenario (e.g., predicting success *at the moment the user clicks "Book"*), we **do not know** the future turn-around times. Using them in the model is target leakage because they are proxy indicators of the outcome.

### 📉 Performance Without Leaking Features
To evaluate true predictive capabilities, we retrained the Random Forest by removing the leaking features (`Avg CTAT` and `Avg VTAT`):
*   *Accuracy*: `61.93%` (exactly matching the baseline distribution of completed rides)
*   *ROC-AUC*: `0.502` (mathematically equivalent to a random coin flip)
*   *F1-Score for Cancellations*: `0.00` (predicted success for all rides)

### 💡 Core Takeaway & Recommendation
*   **Synthetic/Simulated Data Limitation**: The model's complete loss of predictive power (ROC-AUC ~ 0.50) without TAT metrics confirms that in this dataset, ride success is generated independently of variables like locations, weekdays, or hours. There is no underlying pattern to find in the spatial/temporal columns.
*   **Real-World Predictors**: To build a viable ride success classifier in production, we need causal real-world data columns, such as **live driver density** in the pickup zone, the **demand-supply ratio** at the requested hour, **historical user cancellation rates**, **live weather conditions**, and **traffic latency index**.

---

## 🛠️ How to Open and Run the Dashboard

Since this project references a local file source path, Power BI might show a **"Data Source Error"** when you first open the `.pbix` file on a different machine. Follow these simple steps to hook up the dataset:

1.  **Clone this repository** to your local drive:
    ```bash
    git clone https://github.com/yach26/Uber-ride-analytics-powerbi.git
    ```
2.  **Open Power BI Desktop**.
3.  Click on **File > Open Report** and choose **[UBER_Dashboard.pbix](file:///c:/Users/Kailash%20Sharma/OneDrive/Desktop/Dashboard_1_UBER/UBER_Dashboard.pbix)**.
4.  If a warning popup appears stating the data source cannot be found, click **Transform Data** (or go to **Home > Transform Data > Data Source Settings**).
5.  Select the **`uber_cleaned.csv`** entry from the list and click **Change Source...** at the bottom.
6.  Click **Browse**, navigate to the directory where you cloned the repository, and select **`uber_cleaned.csv`**.
7.  Click **OK**, then click **Close** on the data source settings window.
8.  Click **Apply Changes** in the top yellow warning bar to refresh all the data models and visualizations!

---

## 👤 Author
*   **Yachna** — [GitHub Profile](https://github.com/yach26)
*   Email: [sharmayachna40@gmail.com](mailto:sharmayachna40@gmail.com)

*This is my first Power BI Project! Feedbacks, ideas, and suggestions are always welcome.*
