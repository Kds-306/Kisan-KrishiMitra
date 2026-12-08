<div align="center">

# 🌾 Kisan KrishiMitra

### *Kisan ka smart dost* — a simple crop-suggestion web app for farmers

<br>

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Backend-000000?style=for-the-badge&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-Frontend-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/Status-Working%20Project-2E7D32?style=for-the-badge)

<br>

[Features](#-features) •
[How It Works](#-how-it-works) •
[Database](#-database-design) •
[Get Started](#-getting-started) •
[Screenshots](#-screenshots) •
[Roadmap](#-roadmap)

</div>

---

## 📖 About

Many farmers make planting decisions without easy access to expert advice. **Kisan KrishiMitra** is a lightweight web app that helps with one practical question: *which crop suits my land?*

A farmer enters the **soil type**, **water level** and **farm location**, and the app suggests a crop. It also has information pages on major Maharashtra crops and on irrigation, plus an **admin dashboard** to track submissions and see patterns.

It runs on a basic laptop, stores everything in one database file, and is easy for a non-technical person to use.

> **Note:** Crop suggestions are **rule-based** (soil type and water level). This is not a machine learning model.

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 👨‍🌾 For Farmers

- 🔐 Register and log in
- 📋 Dashboard to enter soil type, water level and crop
- 📍 Pick the farm location on a map, or use current location
- 🌱 Get a crop suggestion from the entered conditions
- 🌽 Browse major Maharashtra crops, each with a detail page
- 💧 Learn about irrigation types, importance and challenges
- 💬 Send feedback from the Contact page

</td>
<td width="50%" valign="top">

### 🛠️ For Admins

- 🔑 Separate admin login
- 🗂️ Submissions table with soil, water level, crop, address, coordinates and date
- 🗺️ "View Map" and copy coordinates for every submission
- 📊 Summary cards: total submissions, unique farmers, most common soil
- 👥 Registered farmers list with search
- 📈 Reports page with soil and crop charts
- 📥 Export data to **CSV** and **Excel**

</td>
</tr>
</table>

---

## ⚙️ How It Works

```mermaid
flowchart LR
    A[👨‍🌾 Farmer] --> B[📝 Input Form]
    B --> C[⚙️ Flask Server<br/>routes + rules]
    C --> D[(🗄️ SQLite<br/>agri_drain.db)]
    D --> C
    C --> E[🌱 Crop Suggestion]
    D --> F[🛠️ Admin Dashboard]
```

1. The farmer fills in the form on the dashboard.
2. A Flask route checks the soil type and water level against the suggestion rules.
3. The submission is saved in the database and linked to the farmer's ID.
4. The farmer sees the result, and the admin sees the record on the dashboard.

---

## 🧰 Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Python 3, Flask |
| **Database** | SQLite (`sqlite3`) |
| **Templates** | Jinja2, all pages extend `base.html` |
| **Frontend** | HTML5, CSS3, JavaScript |
| **Maps** | Leaflet + OpenStreetMap |

---

## 🗄️ Database Design

The SQLite file `agri_drain.db` is created when the app starts.

```mermaid
erDiagram
    FARMERS ||--o{ RECOMMENDATIONS : submits
    CROPS ||--o{ RECOMMENDATIONS : suggested_in
    FARMERS ||--o{ CONTACT : sends

    FARMERS {
        int farmer_id PK
        string name
        string mobile
        string password
        datetime registration_date
    }
    CROPS {
        int crop_id PK
        string crop_name
        string crop_type
        string season
        text soil_requirements
        text water_requirements
        int growth_period
    }
    RECOMMENDATIONS {
        int recommendation_id PK
        int farmer_id FK
        int crop_id FK
        string soil_type
        string water_level
        text recommendation_text
        datetime created_date
    }
    CONTACT {
        int contact_id PK
        int farmer_id FK
        string name
        string e_mail
        string sugest
    }
```

---

## 🚀 Getting Started

**Requirement:** Python 3.8 or higher

```bash
# 1. Clone the repository
git clone https://github.com/Kds-306/Kisan-KrishiMitra.git
cd Kisan-KrishiMitra

# 2. (Optional) create a virtual environment
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Linux / macOS

# 3. Install dependencies
pip install flask

# 4. Run the app
python app.py
```

Then open **http://127.0.0.1:5000** in your browser.

> ⚠️ Set your own admin credentials before using the admin portal. Never commit real passwords or the database file to the repository.

---

## 📁 Project Structure

```
Kisan-KrishiMitra/
├── app.py                 # Flask routes and logic
├── agri_drain.db          # SQLite database (created on first run)
├── templates/             # Jinja2 pages: base, home, crop, irrigation, farmer, admin ...
└── static/
    ├── css/               # Styles
    └── images/            # Crop and irrigation images
```

---

## 📸 Screenshots

<details open>
<summary><b>👨‍🌾 Farmer side</b></summary>
<br>

| Home | Farmer Dashboard |
| :---: | :---: |
| <img src="screenshots/home.png" width="400"> | <img src="screenshots/farmer-dashboard.png" width="400"> |

| Register | Login |
| :---: | :---: |
| <img src="screenshots/register.png" width="400"> | <img src="screenshots/login.png" width="400"> |

| Major Crops | Crop Detail (Sugarcane) |
| :---: | :---: |
| <img src="screenshots/crops.png" width="400"> | <img src="screenshots/crop-detail.png" width="400"> |

| Irrigation and Drainage Info | Contact / Feedback |
| :---: | :---: |
| <img src="screenshots/irrigation.png" width="400"> | <img src="screenshots/contact.png" width="400"> |

</details>

<details open>
<summary><b>🛠️ Admin side</b></summary>
<br>

| Admin Login | Farmer Submissions |
| :---: | :---: |
| <img src="screenshots/admin-login.png" width="400"> | <img src="screenshots/admin-dashboard.png" width="400"> |

| Reports and Analytics |
| :---: |
| <img src="screenshots/reports.png" width="400"> |

</details>

---

## 🧪 Testing

Each page, form and database query was tested manually on the Flask development server. I checked that records are saved and read back correctly, and that they stay in the database between sessions.

---

## 🗺️ Roadmap

- [x] Farmer registration and login
- [x] Rule-based crop suggestions
- [x] Map-based farm location
- [x] Admin dashboard, reports and CSV / Excel export
- [ ] Hash passwords (for example with Werkzeug) and move secrets to environment variables
- [ ] Replace rules with a model trained on real agricultural data
- [ ] Weather data and soil-moisture sensor input
- [ ] Marathi and Hindi language support
- [ ] Deploy to a cloud host with proper authentication

---

## 👨‍💻 Author

**Karan Dilip Salunkhe**
MCA (2026), Shivaji University, Kolhapur

[![LinkedIn](https://img.shields.io/badge/LinkedIn-karan--salunkhe--kds-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/karan-salunkhe-kds/)
[![GitHub](https://img.shields.io/badge/GitHub-Kds--306-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Kds-306)

<div align="center">

⭐ If you like this project, please give it a star!

</div>
