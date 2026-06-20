**Government Scheme Finder**

A modern web application that helps citizens discover government welfare schemes, check eligibility, save schemes, manage applications, and receive AI-powered assistance—all in one place.

🔗 Live Demo: https://govt-scheme-finder.onrender.com

## 📖 Overview

Government Scheme Finder is a centralized platform designed to simplify access to government welfare programs. Users can explore available schemes, verify eligibility, save relevant schemes, upload documents, track applications, and receive intelligent recommendations through an AI assistant.

The goal of this project is to bridge the gap between citizens and government benefits by making scheme information easily accessible and user-friendly.

## ✨ Features

### 👤 User Authentication

* User Registration
* Secure Login & Logout
* Password Encryption
* Session Management

### 🔍 Scheme Discovery

* Browse Government Schemes
* Search and Filter Schemes
* View Detailed Scheme Information
* State-Based Scheme Exploration

### ✅ Eligibility Checker

* Personalized Eligibility Assessment
* Instant Eligibility Results
* User-Specific Recommendations

### ❤️ Saved Schemes

* Save Favorite Schemes
* Access Saved Schemes Anytime
* Manage Scheme Collections

### 📝 Application Tracking

* Apply for Eligible Schemes
* Track Application Progress
* View Application History
* Monitor Application Status

### 🤖 AI Assistant

* AI-Powered Guidance
* Scheme Recommendations
* User Query Resolution

### 📂 Document Vault

* Upload Important Documents
* Secure Document Storage
* Easy Document Management

### 💎 Premium Membership

* Razorpay Payment Integration
* Premium User Benefits
* Subscription Management

### 📊 Dashboard

* User Profile Summary
* Saved Schemes Overview
* Application Statistics
* Activity Monitoring

---

## 🛠️ Tech Stack

### Frontend

* HTML5
* CSS3
* JavaScript
* Bootstrap
* Jinja2 Templates

### Backend

* Python
* Flask

### Database

* MongoDB

### Authentication & Security

* Flask-Login
* Flask-Bcrypt

### Payment Gateway

* Razorpay

### AI Integration

* Google Gemini AI

### Deployment

* Render

## 📂 Project Structure

```bash
Government-Scheme-Finder/
│
├── app.py
├── run.py
├── requirements.txt
├── render.yaml
├── Procfile
│
├── templates/
│   ├── index.html
│   ├── dashboard.html
│   ├── schemes.html
│   ├── eligibility.html
│   ├── ai_assistant.html
│   ├── document_vault.html
│   └── ...
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── scrapers/
│   └── scheme_scraper.py
│
└── README.md
```

---

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/government-scheme-finder.git

cd government-scheme-finder
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Environment

**Windows**

```bash
venv\Scripts\activate
```

**Mac/Linux**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root directory.

```env
SECRET_KEY=your_secret_key

MONGO_URI=your_mongodb_connection_string

RAZORPAY_KEY_ID=your_razorpay_key

RAZORPAY_KEY_SECRET=your_razorpay_secret

GEMINI_API_KEY=your_gemini_api_key
```

### 6. Run the Application

```bash
python run.py
```

or

```bash
python app.py
```

Application URL:

http://localhost:5000

## 🌐 Live Application

Visit the deployed application:

https://govt-scheme-finder.onrender.com
---

⭐ If you found this project useful, consider giving it a star on GitHub!
