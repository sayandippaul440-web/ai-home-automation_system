# AI-Based Home Automation System

## 🏠 Overview

The **AI-Based Home Automation System** is a smart IoT-enabled project built using **Python**, **Flask**, and **AI/ML models** to control home appliances using voice commands or a web interface. This system helps automate daily tasks like controlling lights, fans, temperature, and security systems using artificial intelligence.

---

## ✨ Features

* **Voice-Controlled Automation** (via AI/NLP model)
* **Control Appliances via Web Dashboard**
* **Real-Time Device Status Updates**
* **Automation Rules (Schedules & Conditions)**
* **User Authentication & Secure Access**
* **AI-Based Predictions for Power Usage**
* **Cross-Device Compatibility**

---

## 🧠 Technologies Used

* **Python** (Core logic)
* **Flask** (Web framework)
* **HTML, CSS, JavaScript** (Frontend)


---

## 📁 Project Structure

```
AI-Home-Automation/
│
├── app.py                # Flask main file
├── models/               # AI/NLP models
├── static/               # CSS, JS, Images
├── templates/            # HTML pages
├── devices/              # IoT device scripts
├── database/             # DB files
└── README.md             # Project documentation
```

---

## ⚙️ Installation

### 1. Clone the Repository

```
git clone https://github.com/your-username/AI-Home-Automation.git
cd AI-Home-Automation
```

### 2. Install Dependencies

```
pip install -r requirements.txt
```

### 3. Run the Flask Server

```
python app.py
```

Open the browser and visit: **[http://127.0.0.1:5000/](http://127.0.0.1:5000/)**

---

## 🔌 Hardware Requirements

* NodeMCU / Arduino / Raspberry Pi
* Relay Module
* Power Supply
* Sensors (Temperature, Motion, Light)
* WiFi Connectivity

---

## 🗣️ How It Works

1. User gives **voice command** ➝ AI model converts speech to intent.
2. Intent is processed in Python.
3. Flask sends command to device using API/MQTT.
4. The IoT device triggers appliance (ON/OFF).
5. Status is updated in the dashboard.

---

## 📌 API Endpoints

```
POST /control
GET /status
POST /voice
```

---

## 🎯 Use Cases

* Smart lights & fans
* Smart home security
* Energy-efficient automation
* Elderly assistance system

---

## 🚀 Future Improvements

* Mobile App Integration
* Advanced NLP commands
* Face Recognition for Door Unlock
* Energy Optimization using ML



## 📜 License

This project is licensed under the **MIT License**.


