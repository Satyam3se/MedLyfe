<div align="center">

<img src="https://img.shields.io/badge/MedLyfe-Healthcare%20Platform-1a73e8?style=for-the-badge&logo=django&logoColor=white" alt="MedLyfe" height="50"/>

# 🩺 MedLyfe — Your Personal Healthcare Companion

**A comprehensive, AI-powered healthcare management platform built with Django**

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![Django](https://img.shields.io/badge/Django-5.2-092E20?style=flat-square&logo=django&logoColor=white)](https://djangoproject.com)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-AI-4285F4?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

[Features](#-features) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [Project Structure](#-project-structure) • [Screenshots](#-screenshots)

</div>

---

## 📖 About

**MedLyfe** is a full-stack healthcare web application that empowers patients and doctors with digital health tools. From AI-powered symptom checking and virtual consultations to prescription management and real-time health tracking, MedLyfe is your all-in-one medical companion.

> Built for the modern healthcare experience — bridging the gap between patients and doctors through technology.

---

## ✨ Features

### 👤 User Management
- 🔒 **Dual-role authentication** — Separate signup & login flows for **Patients** and **Doctors**
- 📋 **User profiles** with height, weight, and personal health data

### 🤖 AI-Powered Tools
- 🧠 **Symptom Checker** — Describe your symptoms and get AI-powered disease predictions with precautions
- 💊 **Medicine Substitute Finder** — Find cheaper or alternative medicines by name
- 🤖 **Virtual Medical Assistant** — Chat with an AI doctor powered by **Google Gemini**

### 🩺 Doctor–Patient System
- 📅 **Appointment Booking** — Patients can book appointments; doctors can approve/reject/complete them
- 📝 **Digital Prescriptions** — Doctors can create detailed prescriptions with medicine, dosage, and duration
- 📊 **Dosage Log Tracking** — Patients can mark daily medicine intake to stay on track

### 📈 Health Tracker
- ⚖️ **Weight Tracking** — Log daily weight and set target weight goals
- 💉 **Blood Pressure Monitor** — Track systolic/diastolic readings with goal setting
- 🍬 **Glucose Level Tracker** — Monitor blood sugar with target goal management
- 🏃 **Activity Tracker** — Log physical activities with duration and calories burned
- 🥗 **Dietary / Meal Logger** — Record meals (Breakfast, Lunch, Dinner, Snacks) with calorie tracking

### 💬 Real-Time Features
- 📹 **Video Consultation** — Real-time video calling for online doctor consultations
- 💬 **Chat Rooms** — Instant messaging rooms for patient-doctor communication (via WebSockets)

### ℹ️ Informational Pages
- 💰 **Government Health Schemes** — Explore schemes like Ayushman Bharat
- 🤝 **Health Fundraising** — Crowdfunding page for healthcare support
- ℹ️ **About, Contact, Privacy Policy, Terms of Service**

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Django 5.2, Python 3.13 |
| **Database** | SQLite (Dev) / PostgreSQL (Production) |
| **AI / ML** | Google Gemini API, Google Generative AI |
| **Real-time** | Django Channels, WebSockets |
| **Authentication** | Django Auth + Firebase Admin |
| **Frontend** | HTML5, CSS3, Vanilla JS |
| **Storage** | Google Cloud Storage, Firebase |
| **Deployment** | Gunicorn, WhiteNoise, Render |

---

## 📁 Project Structure

```
MedLyfe/
│
├── MedLyfe/                  # Django project settings
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── main/                     # Core application
│   ├── models.py             # Medicine, Symptom, Disease, Prescription, Health models
│   ├── views.py              # All core views
│   ├── urls.py
│   ├── forms.py
│   ├── admin.py
│   ├── templates/            # App-specific templates
│   ├── static/               # App-specific static files
│   └── management/
│       └── commands/         # Custom management commands (data loaders)
│
├── users/                    # User authentication app
│   ├── models.py             # User Profile model
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│   └── templates/users/      # Login, Signup templates
│
├── templates/                # Global HTML templates
│   ├── base.html
│   ├── index.html
│   ├── tracker.html
│   ├── symptom_checker.html
│   ├── substitute1.html
│   ├── appointment.html
│   └── ...
│
├── static/                   # Global static files (CSS, JS, images)
│   └── css/
│
├── requirements.txt          # Python dependencies
├── manage.py                 # Django management script
├── build.sh                  # Render deployment script
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- pip

### 1. Clone the Repository

```bash
git clone https://github.com/Satyam3se/MedLyfe.git
cd MedLyfe
```

### 2. Create & Activate Virtual Environment

```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# Linux/macOS
python -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Set Up Environment Variables

Create a `.env` file in the root directory:

```env
SECRET_KEY=your-django-secret-key
DEBUG=True
GOOGLE_GEMINI_API_KEY=your-gemini-api-key
DATABASE_URL=sqlite:///db.sqlite3
```

### 5. Run Migrations

```bash
python manage.py migrate
```

### 6. Load Initial Medical Data (Optional)

```bash
python manage.py load_medical_data
python manage.py load_medicine_substitutes
```

### 7. Create a Superuser

```bash
python manage.py createsuperuser
```

### 8. Start the Development Server

```bash
python manage.py runserver
```

Visit **http://127.0.0.1:8000/** in your browser.

---

## ☁️ Deployment (Render)

This project is configured for deployment on [Render](https://render.com/).

The `build.sh` script handles:
```bash
pip install -r requirements.txt
python manage.py collectstatic --no-input
python manage.py migrate
```

Set the following environment variables on Render:
- `SECRET_KEY`
- `DEBUG=False`
- `DATABASE_URL` (PostgreSQL URL from Render)
- `GOOGLE_GEMINI_API_KEY`

---

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Satyam Kumar Raj**
- GitHub: [@Satyam3se](https://github.com/Satyam3se)

---

<div align="center">

Made with ❤️ for better healthcare

⭐ **Star this repo if you found it helpful!** ⭐

</div>
