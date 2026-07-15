# 📺 **stc TV Data Analysis & Viewer Insights**

## 📌 **Overview**
This repository contains a comprehensive data analysis of the **stc TV** streaming platform dataset. The project focuses on understanding user behavior, viewing patterns, program class preferences (Movies vs. Series/Episodes), and identifying the top-performing content based on view counts, unique users, and total watch time.

Through structured Data Cleaning, Exploratory Data Analysis (EDA), and Visualizations using Python, this project delivers actionable insights into audience engagement.

---

## 🚀 **Core Key Performance Indicators (KPIs) & Findings**
* **Dataset Size:** `1,048,575` records and `13` features.
* **User Engagement:**
  * **Series/Episodes** represent the majority of consumption with **560,174** records.
  * **Movies** represent **488,401** records.
* **Watch Time Distribution (Averages):**
  * **Series/Episodes** significantly lead in audience retention with an average viewing duration of **~1,639.4 seconds** per session.
  * **Movies** have an average viewing duration of **~762.5 seconds** per session.
* **Top Performing Movie:** *"The Boss Baby"* is the undisputed champion with **23,625 total views**, **3,348 unique users**, and over **10.4M seconds** of total watch time.
* **Top Performing Series:** *"PAW Patrol"* (Season 1, Episode 1) leads the series category with **1,774 total views**.

---

## 🛠️ **Tech Stack & Libraries**
* **Language:** Python 3.x
* **Data Manipulation:** `Pandas`, `NumPy`
* **Data Visualization:** `Matplotlib`, `Seaborn`
* **File Format Supported:** `.xlsb` (Excel Binary Workbook)

---

## 📂 **Project Structure & Workflow**

### **1. Data Loading & Initial Exploration**
* Read and parsed the `.xlsb` dataset.
* Inspected the dataset shape (`1,048,575` rows, `13` columns) and columns list.
* Checked for missing values and discovered `14,038` null values in the `program_desc` column.

### **2. Data Cleaning & Preprocessing**
* Dropped the `program_desc` column due to missing values.
* Checked for duplicate entries (Found `0` duplicates).
* Investigated statistical distributions for viewing duration (`duration_seconds`) to detect averages and potential outliers.

### **3. Exploratory Data Analysis (EDA)**
* Grouped and aggregated the data to compare the performance of **Movies** vs. **Series**.
* Analyzed average watch times per program class.
* Created specialized dataframes for both classes to isolate user behaviors.

### **4. Advanced Aggregations**
* **Movies Analysis:** Grouped by program name to calculate `total_views`, `unique_users`, and `total_watch_time`.
* **Series Analysis:** Grouped by program name, season, and episode to measure granular performance metrics.

### **5. Data Visualization**
* Plotting a count plot comparing the frequency of Movies vs. Series using Seaborn.

---

## 📊 **Key Visualizations**

### **Movies vs. Series Count**
A bar chart highlighting the comparison of total record counts between Movies and Series/Episodes on the platform.

---

## 📈 **Top Content Performance**

### **Top 5 Movies by Views**
| Program Name | Total Views | Unique Users | Total Watch Time (sec) |
| :--- | :---: | :---: | :---: |
| **The Boss Baby** | 23,625 | 3,348 | 10,400,500 |
| **Trolls** | 13,609 | 2,584 | 5,445,289 |
| **The Adventures of Petey and Friends** | 9,510 | 1,679 | 1,063,059 |
| **Moana** | 7,521 | 2,112 | 5,545,960 |
| **Baywatch** | 7,332 | 2,030 | 1,899,745 |

### **Top 5 Series/Episodes by Views**
| Program Name | Season | Episode | Total Views | Unique Users |
| :--- | :---: | :---: | :---: | :---: |
| **PAW Patrol (Pups Make A Splash...)** | 1 | 1 | 1,774 | 407 |
| **Blaze And The Monster Machines** | 1 | 1 | 1,508 | 369 |
| **Shimmer And Shine (The First Wish)** | 1 | 1 | 1,479 | 427 |
| **PAW Patrol (Pups Save The Sea...)** | 1 | 2 | 1,439 | 334 |
| **PAW Patrol (Pup Pup Boogie...)** | 1 | 4 | 1,334 | 283 |

---
## 📬 **Contact**

* **Name:** Ghadeer Al-Shahrani
* **LinkedIn:** [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ghadeer-al-shahrani)
* **Email:** [![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:Ghadeer.999999999@gmail.com)
* **GitHub:** [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/gh-ad-eer)

