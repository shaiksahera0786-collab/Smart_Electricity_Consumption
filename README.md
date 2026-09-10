# ⚡ Smart Electricity Consumption Prediction AI

A machine learning based web application that predicts electricity consumption, calculates appliance-wise energy usage and electricity cost, and provides energy-saving insights.

The project combines **Machine Learning, FastAPI, HTML, CSS, and JavaScript** to create a complete electricity-management application.

---

## 🌐 Live Project

### 🚀 Try the Application

**[🔗 Open Smart Electricity Consumption AI](https://smart-electricity-consumption-ai.netlify.app)**

The complete web application is available through the link above.

---

## 🚀 Features

- ⚡ Electricity consumption calculation
- 💰 Daily and monthly electricity cost calculation
- 🏠 Appliance-wise consumption analysis
- 📊 Electricity consumption dashboard
- 🤖 Machine Learning based electricity consumption prediction
- 💡 Energy-saving recommendations
- 🔌 Appliance power and voltage information
- 🌐 FastAPI backend
- 🎨 Responsive frontend
- 📈 Consumption visualization
- 🔮 Extra Trees Regression model

---

## 🖥️ Application Pages

### 🏠 Home

Introduction and overview of the SmartEnergy application.

### 📊 Dashboard

Displays:

- Total electricity consumption
- Estimated electricity cost
- Average voltage
- Available appliances
- Appliance-wise monthly consumption
- Electricity consumption charts
- Appliance power and voltage information

### 🧮 Calculator

Calculates:

- Daily electricity consumption
- Monthly electricity consumption
- Daily electricity cost
- Monthly electricity cost

The calculation is based on appliance power, usage hours, number of days, and electricity rate.

### 🤖 Prediction

Uses the trained **Extra Trees Regressor** machine learning model to predict electricity consumption.

The prediction uses environmental and lighting-related features from the trained dataset.

### 💡 Savings

Provides energy-saving insights based on appliance usage and electricity consumption.

### 🧾 Bill

Provides electricity bill information and allows users to view bill details.

---

## 🤖 Machine Learning

The project uses an **Extra Trees Regressor** model for electricity consumption prediction.

### Model Features

The trained model uses 27 features:

```text
lights
T1
RH_1
T2
RH_2
T3
RH_3
T4
RH_4
T5
RH_5
T6
RH_6
T7
RH_7
T8
RH_8
T9
RH_9
T_out
Press_mm_hg
RH_out
Windspeed
Visibility
Tdewpoint
rv1
rv2
```

### Model Performance

**Best Model:** Extra Trees Regressor

**R² Score:** 0.6218

The Extra Trees Regressor achieved the best performance among the evaluated regression models.

---

## 📊 Machine Learning Workflow

1. Data Loading
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis
5. Data Visualization
6. Feature Engineering
7. Feature Selection
8. Model Training
9. Model Evaluation
10. Best Model Selection
11. Model Saving
12. FastAPI Integration
13. Web Application Deployment

---

## 🛠️ Technologies Used

### Programming Language

- Python

### Backend

- FastAPI
- Uvicorn
- Pydantic

### Machine Learning

- Scikit-learn
- Extra Trees Regressor
- Joblib

### Data Processing

- Pandas
- NumPy

### Frontend

- HTML5
- CSS3
- JavaScript

### Model Hosting

- Hugging Face

### Deployment

- Render
- Netlify

---

## 📂 Project Structure

```text
Smart_Electricity_Consumption/
│
├── backend/
│   ├── main.py
│   ├── appliances.py
│   └── .env
│
├── frontend/
│   ├── dashboard.html
│   ├── calculator.html
│   ├── bill.html
│   ├── savings.html
│   ├── prediction.js
│   ├── savings.js
│   └── style.css
│
├── dataset/
│
├── models/
│   └── feature_columns.pkl
│
├── notebooks/
│   ├── 01_data_loading.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_data_visualization.ipynb
│   ├── 04_feature_engineering.ipynb
│   ├── 05_model_training.ipynb
│   ├── 06_model_evaluation.ipynb
│   └── 07_save_model.ipynb
│
├── requirements.txt
└── README.md
```

---

## ⚙️ How to Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/shaiksahera0786-collab/Smart_Electricity_Consumption.git
```

### 2. Open the Project Folder

```bash
cd Smart_Electricity_Consumption
```

### 3. Create Virtual Environment

```bash
py -m venv .venv
```

### 4. Activate Virtual Environment

```bash
.venv\Scripts\activate
```

### 5. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 6. Start FastAPI Backend

```bash
uvicorn backend.main:app --reload
```

The backend will run at:

```text
http://127.0.0.1:8000
```

### 7. Open API Documentation

```text
http://127.0.0.1:8000/docs
```

---

## 🔗 Project Links

### 🚀 Live Application

**[Open Smart Electricity Consumption AI](https://smart-electricity-consumption-ai.netlify.app)**

### ⚡ Backend API

[Open FastAPI Backend](https://smart-electricity-consumption.onrender.com)

### 📚 API Documentation

[Open Swagger API Documentation](https://smart-electricity-consumption.onrender.com/docs)

### 💻 GitHub Repository

[View Source Code on GitHub](https://github.com/shaiksahera0786-collab/Smart_Electricity_Consumption)

---

## ☁️ Deployment Architecture

```text
                    USER
                     │
                     ▼
              ┌───────────────┐
              │    NETLIFY    │
              │   FRONTEND    │
              └───────┬───────┘
                      │
                      │ API Requests
                      ▼
              ┌───────────────┐
              │    RENDER     │
              │   FASTAPI     │
              │    BACKEND    │
              └───────┬───────┘
                      │
                      ▼
              ┌───────────────┐
              │ HUGGING FACE  │
              │   ML MODEL    │
              └───────────────┘
```

---

## 🔌 API Endpoints

### Home

```text
GET /
```

Checks whether the FastAPI backend is running.

### Calculate Electricity

```text
POST /calculate
```

Calculates electricity consumption and electricity cost.

### Predict Consumption

```text
POST /predict
```

Uses the trained Extra Trees Regressor model to predict electricity consumption.

### Bill

```text
GET /bill/{bill_number}
```

Retrieves electricity bill information.

---

## 💡 Energy Saving Concept

The main goal of this project is to help users understand how appliance usage affects electricity consumption and cost.

Users can:

- Check appliance power usage
- Calculate electricity consumption
- Estimate electricity costs
- Predict electricity consumption using Machine Learning
- Compare appliance usage
- Get energy-saving recommendations

This helps users make better decisions about appliance usage and reduce unnecessary electricity consumption.

---

## 🔮 Future Enhancements

- Real-time electricity monitoring
- Smart meter integration
- Electricity bill prediction
- Advanced energy-saving recommendations
- Time-series electricity forecasting
- Mobile application
- IoT-based appliance monitoring
- AI-powered personalized energy recommendations

---

## 👩‍💻 Author

**Shaik Sahera**

B.Tech – Artificial Intelligence and Machine Learning

---

## ⭐ Project Highlights

⚡ Smart electricity consumption analysis  
🤖 Machine Learning based prediction  
📊 Interactive electricity dashboard  
💰 Electricity cost calculation  
💡 Energy-saving recommendations  
🔌 Appliance-wise analysis  
🌐 FastAPI REST API  
🎨 Responsive web interface  

---

## 📜 License

This project is created for educational and academic purposes.