# Zippto-Night-Owl-Analysis

Zippto Night Owl: Streamlit dashboard (M5)

Interactive dashboard for the Zippto Night Owl analysis. It reads pre-aggregated data from data/, so it runs in seconds and does not need the 37 MB raw file.

What's in it
Sidebar filters: city, hour band, experiment group, week range. They apply to every tab.
KPIs: delivered orders, GMV, net GMV, AOV, contribution margin per order, on-time %, repeat rate (2+ orders), refund rate.
Overview: summary by city and by hour band, a margin-per-order chart by hour band, and a weekly trend.
Drill-down: break down by week, hour band, city or group, optionally focused on one city, plus a city × hour band heatmap of margin per order.
Experiment: night orders per assigned user by week (free vs control) with the weekly lift, plus the headline statistics with confidence intervals.
Definitions: how every metric is calculated.

Run it locally
bash
cd zippto_streamlit
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py

The app opens at http://localhost:8501.
