Welcome to the weather2 wiki!

# 🌍 **weather2 — Overview**

**weather2** is an automated, multilingual weather report generation pipeline built with **PowerShell** and **SQL Server Express**.  
It produces **static HTML reports in 7 languages**, refreshed every 4 hours.

The pipeline performs the following steps automatically:

- Fetch weather data from an API (Ingestion)  
- Store the data in SQL Server Express (Storage)  
- Calculate a discomfort index (Transformation)  
- Generate HTML output in 7 languages (Output)  
- Deploy the results to GitHub Pages (Orchestration)

---

## 🧩 **Supported Languages (7)**

weather2 generates HTML reports in the following languages:

- **English (EN)**  
- **Japanese (JA)**  
- **Chinese (ZH)**  
- **Korean (KO)**  
- **Russian (RU)**  
- **Arabic (AR)**  
- **Portuguese (PT)**  

The multilingual dictionary is managed inside the PowerShell module,  
and additional languages can be added if needed.

---

## 🗄️ **Architecture**

weather2 operates through the following components:

### **1. Ingestion (PowerShell)**  
- Fetch weather data from the OpenWeatherMap API  
- Parse JSON and extract required fields  
- Write data into SQL Server Express

### **2. Storage (SQL Server Express)**  
- Store weather data per city  
- Keep numeric values for discomfort index calculation  
- Support historical data accumulation

### **3. Transformation (PowerShell)**  
- Calculate discomfort index from temperature, humidity, etc.  
- Generate city rankings  
- Format text using the multilingual dictionary

### **4. Output (HTML)**  
- Generate static HTML pages in 7 languages  
- Include city rankings  
- Include discomfort index explanations  
- Include global map images

### **5. Deployment (GitHub Pages)**  
- Output files to `/docs` automatically  
- Works without GitHub Actions (local push only)

---

## 🔄 **Update Frequency**

- **Automatically updates every 4 hours (6 times per day)**  
- Runs via PowerShell `ScheduledTasks` or Windows Task Scheduler  
- Regenerates HTML on each update and publishes to GitHub Pages

---

## 📦 **Tech Stack**

| Category | Technology |
|---------|------------|
| Scripting | PowerShell |
| Database | SQL Server Express |
| Data Source | OpenWeatherMap API |
| Output | Static HTML (7 languages) |
| Deployment | GitHub Pages |
| Optional | Python (image generation) |

---

## 📈 **Live Output**

[[https://yahikoyama.github.io/weather2/](https://yahikoyama.github.io/weather2/?utm_source=copilot.com)](https://yahikoyama.github.io/weather2/)

---

## 🧑‍💻 **Source Code (MIT License)**

[[https://github.com/yahikoyama/weather2/](https://github.com/yahikoyama/weather2/?utm_source=copilot.com)](https://github.com/yahikoyama/weather2/)

---

## 📝 **Roadmap**

- Add more languages  
- Improve discomfort index formula  
- Expand number of cities  
- Optimize SQL Server schema  
- Enhance PowerShell modularization  
- Improve deployment automation  

---

