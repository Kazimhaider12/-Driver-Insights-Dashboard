# 🚗 Driver Insights Dashboard
<img width="1145" height="638" alt="Driver_1" src="https://github.com/user-attachments/assets/25d70c22-a4bc-4486-9443-287b6462f62c" />


> A multi-page Power BI dashboard built to uncover hidden cancellation patterns, revenue trends, and driver performance issues in ride-hailing data.

---

## 📌 Why I Built This

Working with ride-hailing data, I noticed a critical gap: stakeholders had access to top-line revenue numbers, but **no one could answer the real questions**:

- Why are rides being cancelled at such a high rate?
- Which vehicle types are underperforming?
- Are drivers or customers responsible for incomplete rides?
- What does the revenue trend actually look like month-over-month?

Raw data without structure is just noise. I built this dashboard to turn that noise into **actionable insight**.

---

## 🔍 What Was Wrong in the Data

After digging into the dataset, here's what the data revealed:

### Cancellation Crisis
| Cancelled By | Top Reason | Count |
|---|---|---|
| Driver | Personal & car-related issues | 1,362 |
| Driver | Customer was coughing/sick | 1,354 |
| Driver | Customer-related issues | 1,325 |
| Driver | More than permitted people in vehicle | 1,289 |
| Customer | Wrong address | 462 |
| Customer | AC not working | 457 |
| Customer | Driver asked to cancel | 403 |

### Incomplete Rides
- **Auto** and **Go Mini** had the highest incomplete ride counts (2.3K and 1.8K respectively)
- Reasons: Vehicle breakdown, customer demand issues, other operational failures

### Rating Gap
| Metric | Average Rating |
|---|---|
| Customer Rating | 4.41 |
| Driver Rating | 4.23 |

A consistent 0.18-point gap across **all 7 vehicle types** — indicating a systemic driver experience or support issue, not an isolated one.

### Revenue Blind Spot
- Q1 peak at **19.2M** → Q2 dip → recovery in Q3/Q4
- Seasonal pattern was completely untracked before this dashboard

---

## ✅ What I Fixed (Dashboard Pages)

| Page | What It Shows |
|---|---|
| **Overview** | Revenue (76M), Booking Ratio (148.77K), CR by Customer & Driver, Vehicle Type breakdown |
| **Booking Ratio** | Average VTAT by vehicle type — Uber XL leads at 8.545, Go Sedan lowest at 8.413 |
| **Revenue by Time** | Month-wise booking price trends + Quarter-wise comparison |
| **Cancelling** | Cancelled rides by vehicle type — Auto (6.6K) and Go Mini (5.3K) top the list |
| **Cancelling Rides** | Deep dive: incomplete ride reasons, scatter plot of booking value vs ride distance, driver vs customer cancellation breakdown |

**Interactive Filters:**
- Booking Status slicer (All / Completed / Cancelled / Incomplete / No Driver Found)
- Vehicle Type slicer (Auto / Bike / eBike / Go Mini / Go Sedan / Premier Sedan / Uber XL)

---

## 📈 Business Strategy & Impact

### Problems Solved
1. **Operational Visibility** — Identify high-cancellation drivers before they impact platform ratings
2. **Maintenance Alerts** — Spike in incomplete rides signals vehicle condition issues proactively
3. **Customer Experience** — Exact cancellation reasons give CX team a clear action list (fix AC, address verification, etc.)
4. **Revenue Forecasting** — Q-by-Q seasonality now tracked and plannable
5. **Resource Allocation** — Go Sedan holds 19M in booking value (24.92%) → priority fleet management

### Key Metrics at a Glance
| KPI | Value |
|---|---|
| Total Revenue | 76M |
| Total Bookings | 148.77K |
| Booking Statuses | 5 |
| Vehicle Types | 7 |
| CR by Customer | 10.50K |
| CR by Driver | 27.00K |

---

## 🛠️ Tools Used

- **Power BI Desktop** — Dashboard development
- **DAX** — Custom measures and KPIs
- **Power Query** — Data transformation and cleaning

---

## 📂 Project Structure

```
driver-insights-dashboard/
│
├── README.md
├── Driver_Insights_Dashboard.pbix     # Power BI file
└── screenshots/
    ├── overview.png
    ├── booking_ratio.png
    ├── revenue_by_time.png
    ├── cancelling.png
    └── cancelling_rides.png
```

---

## 🚀 How to Use

1. Download the `.pbix` file
2. Open with **Power BI Desktop** (free download from Microsoft)
3. Use the **Booking Status** and **Vehicle Type** slicers to filter data
4. Navigate between tabs: Overview → Booking Ratio → Revenue by Time → Cancelling → Cancelling Rides

---

## 👤 Author

Built by Kazim Haider Syed 
Connect on https://www.linkedin.com/in/kazim-haider-syed-2293122b1/

---

*Data without a dashboard is just noise. A dashboard without insight is just decoration. This one does both.*
