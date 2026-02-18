# movie-industry-analytics-qlik-
Interactive Movie Industry Analytics Dashboard built using Qlik Sense with KPI modeling and sentiment analysis.
# 🎬 Movie Industry Analytics Dashboard (Qlik Sense)

## 📌 Project Overview

This project presents an interactive Business Intelligence dashboard built using **Qlik Sense** to analyze movie industry data.  

The dashboard transforms raw movie datasets into actionable insights related to:

- Audience vs Critic alignment
- Sentiment distribution
- Genre performance
- Studio dominance
- Budget vs Revenue relationship
- Profitability trends

The goal of this project is to apply data analytics and KPI modeling techniques to generate meaningful business insights from real-world movie data.

---

## 🎯 Business Problem Statement

Movie studios and analysts often need answers to questions such as:

- Do audience ratings impact box office performance?
- Which genres generate higher revenue?
- How does budget influence profitability?
- Are critics aligned with audience opinions?
- Which studios dominate global revenue?

This dashboard addresses these strategic questions using data-driven analysis.

---

## 🛠 Tools & Technologies Used

- Qlik Sense Desktop
- Qlik Script (Data Load Editor)
- Excel & CSV Datasets
- Associative Data Modeling
- KPI Calculations
- Data Visualization Techniques

---

## 📊 Key KPIs Designed

| KPI | Qlik Expression |
|------|----------------|
| Average Audience Score | `Avg(AudienceScore)` |
| Total World Gross | `Sum(WorldGross)` |
| Average Profitability | `Avg(Profitability)` |
| Total Movies | `Count(Movie)` |
| Negative Sentiment % | `Count({<Sentiment={'Negative'}>} Movie) / Count(Movie)` |

---

## 📈 Key Insights

- Average Audience Score: **61.27**
- Total World Gross: **154.5K**
- Total Movies Analyzed: **970**
- Negative Sentiment Rate: **30%**
- Critics align with audiences approximately **70% of the time**
- Horror genre dominates review volume
- Some highly rated movies underperform at the box office
- Revenue trend shows steady growth between 2007–2013

---

## 📊 Dashboard Sections

### 1️⃣ Voices of Audience & Critics
- Sentiment Breakdown
- Audience Score KPI
- Critic Trends Over Time
- Underrated Gems Analysis

### 2️⃣ Film Industry Pulse
- Studio-wise World Gross
- Genre Distribution
- Yearly Revenue Trends
- Budget vs World Gross Correlation

---

## 🧠 Data Modeling Approach

- Combined multiple data sources (CSV + Excel)
- Used Qlik’s associative model for dynamic filtering
- Created calculated measures for KPI tracking
- Designed interactive filters for Genre, Studio, Year, and Budget

---

## 📂 Repository Structure
---

## 🚀 How to Run the Project

1. Download the `.qvf` file from the repository.
2. Open it in **Qlik Sense Desktop**.
3. Explore the interactive dashboards using filters.

---

## 💡 Future Enhancements

- Add predictive revenue modeling using Python
- Integrate NLP-based sentiment scoring
- Deploy dashboard on Qlik Cloud
- Automate data refresh pipeline

---

## 👩‍💻 Author

**Poojitha**  
BTech – Data Science 
Aspiring Data Analyst | Business Intelligence Enthusiast  

---

⭐ If you found this project interesting, feel free to explore and connect!
