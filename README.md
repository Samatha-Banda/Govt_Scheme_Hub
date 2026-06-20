** Government Scheme Finder**

A full-stack web application that helps citizens discover, check eligibility, save, and apply for government welfare schemes through a user-friendly platform.

🌐 Live Demo

Demo: https://govt-scheme-finder.onrender.com

📌 Project Overview

Government Scheme Finder is designed to simplify access to government welfare programs by providing a centralized platform where users can:

Search and explore government schemes
Check eligibility based on personal details
Save favorite schemes
Track application progress
Manage important documents
Get AI-powered assistance
Upgrade to premium features for enhanced experience

The platform aims to bridge the gap between citizens and government welfare initiatives by making information easily accessible and understandable.

🚀 Features

👤 User Authentication
User Registration
Secure Login & Logout
Password Encryption using Bcrypt
Session Management

📋 Scheme Discovery
Browse Government Schemes
Detailed Scheme Information
Category-Based Filtering
State-Specific Schemes

✅ Eligibility Checker
Personalized Eligibility Assessment
Instant Eligibility Results
User Profile Based Recommendations

❤️ Saved Schemes
Save Favorite Schemes
Access Saved Schemes Anytime
Easy Scheme Management

📝 Application Management
Apply for Eligible Schemes
Track Application Status
View Application History
Progress Tracking Dashboard

🤖 AI Assistant
AI-Powered Government Scheme Guidance
User Query Resolution
Personalized Recommendations

📂 Document Vault
Secure Document Storage
Upload Important Documents
Manage User Documents

💎 Premium Membership
Razorpay Payment Integration
Premium User Features
Subscription Upgrade System

📊 Dashboard
User Profile Overview
Application Statistics
Saved Schemes Overview
Progress Monitoring

🛠️ Tech Stack

Frontend
HTML5
CSS3
JavaScript
Bootstrap
Jinja2 Templates
Backend
Python
Flask
Database
MongoDB
Authentication & Security
Flask-Login
Flask-Bcrypt
Payments
Razorpay
AI Integration
Google Gemini AI
Deployment
Render

📁 Project Structure

govscheme/
│
├── app.py
├── run.py
├── requirements.txt
├── render.yaml
├── procfile
│
├── templates/
│   ├── index.html
│   ├── dashboard.html
│   ├── schemes.html
│   ├── scheme_detail.html
│   ├── eligibility.html
│   ├── ai_assistant.html
│   ├── document_vault.html
│   └── ...
│
├── static/
│   ├── css/
│   ├── js/
│
├── scrapers/
│   └── scheme_scraper.py
│
└── SETUP_GUIDE.md

⚙️ Installation

1️⃣ Clone Repository
git clone https://github.com/your-username/government-scheme-finder.git
cd government-scheme-finder
2️⃣ Create Virtual Environment
python -m venv venv
Activate Environment
Windows
venv\Scripts\activate
Linux / Mac
source venv/bin/activate
3️⃣ Install Dependencies
pip install -r requirements.txt
4️⃣ Configure Environment Variables

Create a .env file in the project root:

SECRET_KEY=your_secret_key

MONGO_URI=your_mongodb_connection_string

RAZORPAY_KEY_ID=your_razorpay_key

RAZORPAY_KEY_SECRET=your_razorpay_secret

GEMINI_API_KEY=your_gemini_api_key
5️⃣ Run Application
python run.py

or

python app.py

Application will run at:

http://localhost:5000

