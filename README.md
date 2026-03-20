# 🛡️ GigShield

### AI-Driven Parametric Income Protection for Gig Workers



## 🎯 The Problem

India's gig workers — delivery partners on Swiggy, Zomato, Blinkit, Zepto — earn **₹3,000–₹7,000 weekly** but have **zero income protection**. A sudden rainstorm, AQI spike, or civic restriction can wipe out an entire day's earnings.

Existing insurance products fail them by:

* 🏥 Focusing on health/accidents, not **income loss**
* 📋 Requiring **manual claims** with long processing times
* 💰 Being simply **unaffordable** on a gig income



## ✨ Features

||Feature|Description|
|-|-|-|
|⚡|**Parametric Triggers**|Auto-claim on rainfall, heat, AQI, flood alerts — no forms needed|
|🤖|**AI Pricing**|Personalized premiums via gradient boosted ML models|
|🔍|**Fraud Detection**|Isolation Forest flags anomalous claims in real time|
|📍|**Location Validation**|GPS-verified worker presence in disruption zone|
|📱|**Mobile-First**|Android interface built for workers on the move|
|📊|**Admin Dashboard**|Real-time analytics, claim supervision, and fraud alerts|





## 💡 How It Works

**Step 1 — Enrollment**

> Worker signs up → selects plan → AI calculates risk score → premium assigned → coverage active

**Step 2 — Monitoring**

> System continuously checks Weather APIs, AQI feeds, and Civic alert services

**Step 3 — Auto Claim**

> Disruption detected → Location verified → Fraud check → Loss calculated → Payment sent



**Compensation Formula:**
Payout = Hourly Income Rate × Lost Time × Coverage Factor × Trust Score



## 💰 Weekly Plans



|Plan|Weekly Fee|Max Coverage|
|:-:|:-:|:-:|
|🌱 Starter|₹29|₹500|
|⭐ Standard|₹59|₹1,200|
|🚀 Advanced|₹99|₹2,500|





Dynamic pricing adjusts based on: disruption history · location safety · claim-free record · pollution forecasts · multi-zone operation





## 🚨 Trigger Events

|Trigger|Condition|Data Source|
|-|-|-|
|🌧️ Rain|Above rainfall threshold|Weather API|
|🌡️ Extreme Heat|Above safe temperature limit|Weather API|
|😷 Pollution|Severe AQI reading|AQI Feed|
|🌊 Flood Alert|Official government warning|Government API|
|🚧 Movement Restriction|Verified civic notice|Public Alerts|





## 🏗️ Architecture



**Client Layer**

* 📱 Mobile App (Workers) — Policy tracking, notifications, location validation
* 🖥️ Web Panel (Admins) — Analytics, claim supervision, fraud alerts





**Backend — Spring Boot (Java)**

* Authentication · Policy Engine · Trigger Monitor · Claims Processor





**ML Service — Python FastAPI**

* Gradient Boost → Risk-based pricing
* Isolation Forest → Fraud detection
* Time Series → Predictive disruption insights





**Data Layer**

* MySQL (primary storage) · Redis (optional caching) · HikariCP (connection pooling)





**External Integrations**

* 🌦️ Weather API · 🌫️ AQI Data · 🗺️ Map Services · 💳 Payment Sandbox





## 💻 Tech Stack

🎨 Frontend

|Tool|Purpose|
|-|-|
|React|UI Framework|
|Tailwind CSS|Styling|
|Recharts|Data Visualization|
|Leaflet|Maps|
|Axios|API Calls|
|JWT|Authentication|





⚙️ Backend

|Tool|Purpose|
|-|-|
|Spring Boot (Java)|Business Logic|
|Spring Security|Auth \& Authorization|
|JPA / Hibernate|ORM|
|Maven|Build Tool|





🤖 Machine Learning

|Tool|Purpose|
|-|-|
|Python FastAPI|ML Service Layer|
|Scikit-learn|Modeling Framework|
|Gradient Boost|Risk Pricing|
|Isolation Forest|Fraud Detection|
|Pandas|Data Processing|





🏠 Infrastructure

|Tool|Purpose|
|-|-|
|MySQL|Primary Database|
|Redis|Caching (optional)|
|Docker|Containerization|
|GitHub Actions|CI/CD|
|Spring Actuator|Monitoring|





📁 Repository Structure



gigshield/
├── frontend/          # React mobile + web UI
├── backend/           # Spring Boot API
├── ml-service/        # Python FastAPI ML models
├── mock-services/     # Simulated weather / payment APIs
├── documentation/     # Architecture \\\& API docs
└── README.md





## 🗺️Roadmap

* **Stage 1** — Architecture planning, initial UI, documentation
* **Stage 2** — Auth, policy engine, premium calculator, trigger monitor
* **Stage 3** — Fraud analytics, AI pricing, payment simulation
* **Stage 4** — Full testing, deployment, demo preparation





## ⚠️ Coverage Scope



GigShield **only** covers income loss from external disruptions.

❌ **Not included:** medical · life insurance · accidents · vehicle repair · personal assets





## 👥 Team



|Member|Role|
|:-:|:-:|
|**Ravada Midhun Kumar**|🤖 AI Development|
|**Sulthan Hasan Chintapalli**|⚙️ Backend Development|
|**Ankata Siddartha**|🎨 Frontend Development|
|**Arja Manish**|🔒 Security Engineer|



*Built with ❤️ for India's gig workforce at Guidewire DEVTrails Hackathon 2026*

⭐ Star this repo if you believe in protecting gig worker livelihoods!

