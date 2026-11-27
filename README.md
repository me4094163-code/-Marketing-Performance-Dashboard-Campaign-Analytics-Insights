# 📊 Marketing Performance Dashboard — Campaign Analytics & Insights

## 📌 Project Overview

This interactive **Power BI** dashboard evaluates the performance of **200K multi-channel marketing campaigns** across **2021**. It delivers a comprehensive view of ad spend pacing, engagement efficiency (**CTR**), return on investment (**ROI**) by campaign type, geographic click distribution, and customer audience segmentation—powered by dynamic filtering across **Channel**, **Date**, and **Company**.

## 🖼️ Dashboard Preview

![Marketing Performance Dashboard](./marketing_performance_dashboard.png)

## 🎯 Key Performance Indicators (KPIs)

| Metric | Value | Description |
| ----- | ----- | ----- |
| **Total Campaigns** | **200K** | Total number of executed marketing campaigns analyzed. |
| **Clicks** | **110M** | Cumulative user clicks generated across all channels and locations. |
| **Impressions** | **1B** | Total ad impressions delivered across target customer segments. |
| **Marketing Spend** | **$2.50B** | Total budget invested across all digital and content channels. |
| **CTR (Click-Through Rate)** | **10% (0.10)** | Overall click efficiency relative to total impressions (`Clicks / Impressions`). |

## 🎛️ Interactive Campaign Filters

The dedicated left-hand **Campaign Filters** sidebar provides cross-filtering across every visual:

* **Channel Used:** Slice performance across `Email`, `Google Ads`, `Instagram`, `YouTube`, `Website`, and `Facebook`.
* **Date:** Isolate specific months or time periods across the 2021 campaign calendar.
* **Company:** Compare campaign efficiency and spend across individual participating companies.

## 📈 Visual Breakdown & Key Insights

### 1. Monthly Marketing Spend *(Line Chart)*

* **Consistent Budget Pacing:** Monthly spend holds steady between **$205M and $214M** throughout 2021, peaking around **August 2021**.
* **February Calendar Dip:** Spend drops sharply to **~$191M in Feb 2021**, closely aligning with the shorter 28-day month rather than a drop in daily campaign velocity.

### 2. Marketing Spend by Channel *(Clustered Column Chart)*

* **Balanced Omnichannel Allocation:** Budget is distributed almost identically across all six channels—**$0.42B** each for `Email`, `Google Ads`, `Instagram`, `YouTube`, and `Website`, and **$0.41B** for `Facebook`.

### 3. ROI by Campaign Type *(Clustered Column Chart)*

| Campaign Type | Average ROI |
| ----- | ----- |
| **Influencer** | **501.11%** |
| **Search** | **500.84%** |
| **Display** | **500.66%** |
| **Email** | **499.43%** |
| **Social Media** | **499.18%** |

* All five campaign formats deliver strong, tightly clustered returns averaging **~500% ROI**, with **Influencer** and **Search** campaigns marginally outperforming the rest.

### 4. Marketing Clicks by Location *(Clustered Column Chart)*

* **Even Regional Engagement:** Click volume is evenly distributed across five major US metropolitan markets, led slightly by **New York (22.1M)** and **Miami (22.1M)**, followed closely by **Chicago (22.0M)**, **Los Angeles (22.0M)**, and **Houston (21.9M)**.

### 5. Customer Segment Distribution *(Donut Chart)*

* **Equal Audience Coverage:** The **200K** campaigns are split evenly at **40K campaigns (20%)** per audience segment:
  * **Foodies** (`40K`)
  * **Tech Enthusiasts** (`40K`)
  * **Outdoor Adventurers** (`40K`)
  * **Health & Wellness** (`40K`)
  * **Fashionistas** (`40K`)

## 💡 Business Recommendations

1. **Move from Equal Spend to Performance-Weighted Budgeting:** Since spend is currently spread uniformly across channels and segments, run targeted A/B tests reallocating incremental budget toward top-ROI formats (**Influencer** and **Search**) to maximize incremental returns.
2. **Track Down-Funnel Efficiency:** Pair the strong **10% CTR** with **Cost Per Click (CPC)** and **Conversion Rate** metrics to verify that high-click cities like New York and Miami translate proportionally into net revenue.
3. **Normalize Monthly Targets by Day Count:** Account for shorter calendar months (like February's $191M dip) by monitoring **Daily Average Spend** alongside monthly totals for more accurate pacing reviews.
4. **Uncover Micro-Segment Winners:** Use the **Channel** and **Company** slicers together to identify high-performing combinations (e.g., *Tech Enthusiasts via YouTube* or *Fashionistas via Instagram*) that are masked by high-level averages.

## 🛠️ Tools & Techniques Used

* **Tool:** Microsoft Power BI Desktop
* **Core DAX Measures:**

```dax
Total Campaigns = COUNTROWS(Marketing_Campaigns)
Total Clicks = SUM(Marketing_Campaigns[Clicks])
Total Impressions = SUM(Marketing_Campaigns[Impressions])
Total Spend = SUM(Marketing_Campaigns[Acquisition_Cost])
CTR = DIVIDE([Total Clicks], [Total Impressions], 0)
Average ROI = AVERAGE(Marketing_Campaigns[ROI])
```

* **Design:** Executive forest-green & white card theme, icon-enhanced KPI headers, custom left filter pane, and clean data labels for rapid scanning.

## 🚀 How to Use

1. Clone this repository:

```bash
git clone https://github.com/me4094163-code/marketing-performance-dashboard.git
```

2. Open the `.pbix` file in **Microsoft Power BI Desktop**.
3. Use the **Channel**, **Date**, and **Company** dropdown filters on the left panel to explore campaign metrics dynamically.

## 📬 Contact

Created by **Mohamed Essam** – feel free to connect!

* **LinkedIn:** [Mohamed Essam](https://www.linkedin.com/in/mohamed-essam-009a2132a)
* **GitHub:** [me4094163-code](https://github.com/me4094163-code)
* **Email:** [Me4094163@gmail.com](mailto:Me4094163@gmail.com)
