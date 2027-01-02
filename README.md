# 🏡 Global Airbnb Performance Dashboard | Power BI

An interactive Power BI dashboard analysing Airbnb's global performance across 10 cities, focusing on listing growth, market share, pricing, customer ratings, review trends, and host verification.

## 📂 Power BI File

- [Download Power BI Dashboard (.pbix)](https://drive.google.com/file/d/1yh33CmlY4fexvgkd8ysldfJx05fpqpO6/view?usp=sharing)
- [View Dashboard Demo](https://drive.google.com/file/d/1aNth--QJAsdywAObkdiMog0jipurIyjF/view?usp=sharing)

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Business Problem](#-business-problem)
- [Dashboard Preview](#-dashboard-preview)
- [Project Scope](#-project-scope)
- [Questions Explored](#-questions-explored)
- [Key Performance Indicators](#-key-performance-indicators)
- [Key Findings](#-key-findings)
- [Business Insights and Recommendations](#-business-insights-and-recommendations)
- [Tools and Technologies](#-tools-and-technologies)
- [Project Workflow](#-project-workflow)
- [Key Learnings](#-key-learnings)
- [Project Files](#-project-files)
- [Acknowledgements](#-acknowledgements)
- [Author](#-author)

## 📊 Project Overview

This project explores Airbnb listings and reviews across 10 major cities using Microsoft Power BI.

The objective is to understand how Airbnb's listing market has evolved over time, how listings are distributed across cities, and how different cities compare in terms of pricing, customer ratings, review activity, and host verification.

The project uses the Airbnb Listings & Reviews dataset available on Maven Analytics.

## 🎯 Business Problem

Airbnb operates across multiple cities with different property types, pricing patterns, and customer experiences.

Understanding these differences can help identify major markets, evaluate customer satisfaction, and explore changes in listing growth over time.

This dashboard brings these aspects together in an interactive format to make the data easier to explore and interpret.

**Main KPI:** Total Listings

## 🖥️ Dashboard Preview

### Page 1 – Global Performance & Listing Growth

![Global Airbnb Performance Dashboard](screenshots/Overview_page_screenshot.png)

This page provides an overview of Airbnb's global performance through key metrics and historical listing trends.

**Highlights:**
- Overview of total listings, cities, hosts, property types, and reviews.
- Historical growth of new listings from 2008 to 2021.
- Comparison of listing trends across different room types.
- Identification of major growth phases and changes in listing activity.

### Page 2 – Market Share & Ratings

![Airbnb Market Share and Ratings Dashboard](screenshots/Ratings_page_screenshot.png)

This page focuses on comparing Airbnb's performance across different cities.

**Highlights:**
- City-wise listing distribution and Superhost contribution.
- Cumulative market share analysis.
- Average price comparison across different room types.
- City-wise average customer ratings.
- Interactive selection between overall and detailed ratings.

### Page 3 – Reviews & Host Verification

![Airbnb Reviews and Host Verification Dashboard](screenshots/Reviews_page_screenshot.png)

This page explores guest review behaviour, review seasonality, and host verification.

**Highlights:**
- Review frequency analysis.
- Distribution of reviewers based on the number of reviews written.
- Cumulative reviewer analysis.
- Seasonal patterns in review activity.
- Host identity verification and profile picture analysis.

## 📁 Project Scope

| Metric | Value |
|---|---:|
| Total Listings | 279,712 |
| Total Hosts | 182,024 |
| Cities | 10 |
| Property Types | 144 |
| Total Reviews | 5.37 Million |
| Timeline | 2008–2021 |

*Values are based on the dashboard.*

## 🔍 Questions Explored

**1. Listing Growth**
- How has the number of new Airbnb listings changed over time?
- Which room types contribute most to listing growth?
- What major changes can be observed in different growth phases?

**2. Market Share**
- Which cities account for the largest share of Airbnb listings?
- How are Superhost listings distributed across cities?
- What is the cumulative market share of the leading cities?

**3. Pricing Analysis**
- How does average pricing vary across different room types?
- Which room types have comparatively higher average prices?

**4. Ratings and Reviews**
- How do average customer ratings differ across cities?
- How frequently do guests write reviews?
- Are there any seasonal patterns in review activity?
- How many reviews do guests typically write?

**5. Host Verification**
- What percentage of hosts have both verified identities and profile pictures?
- What does the host verification distribution look like?

## 📈 Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Listings | 279,712 |
| Total Cities | 10 |
| Total Hosts | 182,024 |
| Property Types | 144 |
| Total Reviews | 5,373K |

## 💡 Key Findings

- **Growth:** New listings peaked in 2015, recovered slightly in 2019, and fell sharply from 2020.
- **Market Share:** Paris, New York, and Sydney together hold 48.38% of total listings.
- **Ratings:** Mexico City recorded the highest average rating (94.8), while Hong Kong recorded the lowest (89.7).
- **Reviews:** 86.5% of reviewers wrote only one review.
- **Trust:** 66.9% of hosts have both a verified identity and a profile picture.

## 📌 Business Insights and Recommendations

Based on the dashboard analysis, some potential business actions include:

- **Market Concentration:** Explore opportunities in cities with comparatively smaller listing shares.
- **Customer Experience:** Investigate factors that may contribute to differences in customer ratings across cities.
- **Pricing Strategy:** Evaluate pricing differences across room types to understand market positioning.
- **Host Trust:** Encourage hosts to complete identity verification and maintain updated profile information.
- **Seasonality:** Use review activity trends to better understand customer engagement patterns.

## 🛠️ Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data preparation and transformation |
| DAX | Measures and analytical calculations |
| Data Modelling | Organizing and connecting datasets |
| Power BI Visuals | Presenting insights interactively |

## ⚙️ Project Workflow

1. **Dataset Selection:** Obtained the Airbnb Listings & Reviews dataset from Maven Analytics.
2. **Data Understanding:** Explored the available tables, columns, and their meanings.
3. **Business Questions:** Identified relevant questions to guide the analysis.
4. **Data Preparation:** Examined and prepared the dataset for analysis.
5. **Data Modelling:** Worked with the listing and review datasets.
6. **Visualization:** Developed three interactive dashboard pages to communicate findings.

## 📚 Key Learnings

Through this project, I strengthened my understanding of:

- The importance of selecting appropriate color palettes for dashboards.
- Choosing suitable visualizations based on analytical requirements.
- Creating meaningful DAX measures and calculations.
- Understanding cumulative calculations and market share analysis.
- Analysing review frequency and seasonal patterns.
- Using interactive features such as bookmarks.
- Improving dashboard readability and visual storytelling.
- Thinking like an analyst by understanding the story behind every visual.

## 📂 Project Files

```text
airbnb-performance-dashboard/
│
├── README.md
│
├── screenshots/
│   ├── Overview_page_screenshot.png
│   ├── Rating_page_screenshot.png
│   └── Reviews_page_screenshot.png
```

## 🙌 Acknowledgements

- **Dataset:** [Maven Analytics – Airbnb Listings & Reviews](https://mavenanalytics.io/data-playground/airbnb-listings-reviews)
- **Learning Resource:** Mansi Goel (Mansi G.) – YouTube tutorial.

This is a tutorial-guided practice project developed to strengthen my understanding of Power BI, dashboard development, KPI analysis, and business-oriented data visualization.

## 👨‍💻 Author

**Nitesh Barnwal**

B.Tech CSE | Aspiring Data Analyst

- GitHub: [nitesh-barnwal](https://github.com/nitesh-barnwal)
- LinkedIn: [Nitesh Barnwal](https://www.linkedin.com/in/nitesh-barnwal/)
- [LinkedIn Project Post](https://lnkd.in/p/dRrK7Vhc)

---

⭐ If you find this project interesting, feel free to explore the repository!
