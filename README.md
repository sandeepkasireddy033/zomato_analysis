# zomato_analysis

# Zomato Restaurant Data Analysis

A comprehensive Exploratory Data Analysis (EDA) of Zomato restaurant listings in Bengaluru, examining restaurant ratings, service availability (online ordering and table booking), location density, cuisine preferences, and pricing tiers.

---

## 📊 Dataset Overview

The dataset is loaded directly from the cleaned Zomato dataset (`zomato_cleaned_data.csv`) and contains **51,042 records** across **10 core features** (plus engineered categorical features).

| Feature | Type | Description |
| :--- | :--- | :--- |
| `name` | Object | Name of the restaurant (8,723 unique restaurants) |
| `online_order` | Object | Online ordering availability (`Yes` / `No`) |
| `book_table` | Object | Table booking availability (`Yes` / `No`) |
| `rate` | Float | Restaurant rating (ranging from `1.8` to `4.9`) |
| `votes` | Integer | Total number of customer votes |
| `location` | Object | Neighborhood/locality in Bengaluru (42 unique locations) |
| `rest_type` | Object | Restaurant format (e.g., Quick Bites, Casual Dining, Cafe) |
| `cuisines` | Object | Types of cuisines served (70 unique categories) |
| `costfor2` | Integer | Approximate meal cost for two people (₹40 to ₹6,000) |
| `type` | Object | Listing service category (e.g., Delivery, Dine-out, Buffet) |[cite: 1]

---

## 🎯 Analysis Objectives

1. **Rating Distribution:** Understand the overall spread, central tendency, and categorization of restaurant ratings[cite: 1].
2. **Service Impact:** Analyze how online ordering and table booking options influence customer ratings[cite: 1].
3. **Location & Format Trends:** Identify high-density restaurant hubs and dominant restaurant types[cite: 1].
4. **Cuisine Analysis:** Explore popular cuisine offerings and their corresponding ratings[cite: 1].
5. **Popularity & Engagement:** Discover patterns in customer vote counts across pricing and service tiers[cite: 1].

---

## 🛠️ Data Cleaning & Feature Engineering

* **Data Integrity:** Verified zero missing values (`0.0%` nulls across all columns) and zero exact duplicate rows[cite: 1]. Duplicate restaurant names (`42,319` occurrences) are retained intentionally as multi-service listings appear across different categories such as *Delivery* and *Dine-out*[cite: 1].
* **Type Casting & Cleanup:** Converted the `rate` column cleanly to numeric `float64` and dropped the redundant `Unnamed: 0` index column[cite: 1].
* **Engineered Features:**
  * `rating_category`: Binned continuous ratings into `Poor` (< 3.0), `Average` (3.0–3.49), `Good` (3.5–3.99), `Very Good` (4.0–4.49), and `Excellent` (≥ 4.5)[cite: 1].
  * `cost_category`: Segmented `costfor2` into `Budget` (≤ ₹200), `Moderate` (₹201–₹500), `Premium` (₹501–₹1,000), and `Luxury` (> ₹1,000)[cite: 1].

---

## 🔍 Key Insights

* **Ratings Profile:** Restaurant ratings follow an approximately normal distribution with a **mean of 3.70**, a **median of 3.70**, and a standard deviation of `0.40`[cite: 1]. Over half of all listings (**53.8%**) fall into the **Good** (3.5–3.99) tier, while only **2.4%** achieve **Excellent** (≥ 4.5) status[cite: 1].
* **Pricing Breakdown:** Nearly half of the market (**49.2%**) falls under the **Moderate** price tier (₹201–₹500 for two), followed by **Premium** (**25.0%**), **Budget** (**15.6%**), and **Luxury** (**10.3%**)[cite: 1].
* **Market Dominance:** **BTM** is the most densely populated restaurant locality (`5,056` listings), **Quick Bites** is the most common restaurant type (`19,010` listings), and **Delivery** is the leading service category (`25,579` listings)[cite: 1].
* **Digital & Booking Adoption:** **59.2%** (`30,228`) of listed restaurants support online ordering, whereas only **12.6%** (`6,416`) offer table reservations[cite: 1].

---

## 💻 Tech Stack & Dependencies

* **Python 3**[cite: 1]
* **Pandas & NumPy** — Data loading, cleaning, and feature engineering[cite: 1]
* **Matplotlib & Seaborn** — Statistical plotting and visual exploration[cite: 1]

---

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
