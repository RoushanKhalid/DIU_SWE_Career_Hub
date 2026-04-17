
![Python](https://img.shields.io/badge/Python-3.11-blue)
![Flask](https://img.shields.io/badge/Flask-Backend-black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue)
![Groq](https://img.shields.io/badge/AI-Groq-green)

# 🚀 DIU SWE Career Hub  

### AI-Assisted Recruitment System for DIU Software Engineering Department  

The **DIU SWE Career Hub** is a web-based recruitment platform designed to streamline hiring processes for faculty, lab support, and administrative roles within the **Software Engineering Department of Daffodil International University (DIU)**.  

It provides a **centralized job portal** enhanced with an **AI-powered chatbot**, enabling applicants to easily explore opportunities, understand requirements, and navigate the application process.  

---

## 🌟 Key Features  

### 👨‍🎓 For Applicants  
- ✅ **Job Listings Dashboard** – View available job openings with descriptions, requirements, and salary details  
- ✅ **Easy Application System** – Submit applications through a structured form  
- ✅ **AI Chatbot Assistance** – Get instant answers to job-related queries  

### 🛠 For Administrators  
- 🔐 **Secure Admin Panel** – Authentication-based access  
- 📊 **Job Management** – Create, update, and delete job postings  
- 📁 **Application Management** – Review and manage submitted applications  

---

## 📸 Screenshots

### 🏠 Homepage
![Homepage](assets/home.png)

### 🤖 Chatbot Interface
![Chatbot](assets/chatbot.png)

### 📋 Job Listings
![Job Listings](assets/vacancy.png)

### 🛠 Admin Panel
![Admin Panel](assets/admin.png)
---
## 🤖 AI Chatbot  

- 💬 Integrated **AI chatbot using Groq API (LLaMA 3.1)**  
- 📌 Provides responses based on **real-time job data from the database**  
- 🚫 Prevents hallucination when no jobs are available  
- ⚡ Fast and lightweight inference using Groq  

---

## 🛠 Tech Stack  

| Layer       | Technology |
|------------|-----------|
| **Backend** | Flask (Python) |
| **Database** | PostgreSQL |
| **Frontend** | HTML, CSS |
| **AI Model** | Groq (LLaMA 3.1) |
| **Environment** | Python Virtual Environment |

---

## 🧩 System Improvements  

- 🔄 Migrated database from **MySQL → PostgreSQL**  
- 🤖 Replaced deprecated OpenAI integration with **Groq API**  
- ⚙️ Improved backend stability and error handling  
- 🔐 Secured sensitive data using `.env` and `.gitignore`  
- 🐛 Fixed schema mismatch issues (e.g., invalid columns)  

---

## 👨‍💻 My Contribution  

This project was originally developed as a **3rd year academic project** in collaboration with **SK Roushan Khalid**.  

### ✨ My Enhancements:  
- Integrated **AI chatbot using Groq API**  
- Migrated database from **MySQL to PostgreSQL**  
- Fixed backend issues and improved system reliability  
- Implemented **secure environment variable handling**  
- Improved chatbot logic to use **real database context**  

🔗 **Pull Requests:**  
- Chatbot + PostgreSQL Migration: https://github.com/RoushanKhalid/DIU_SWE_Career_Hub/pull/2  
- README Enhancement: https://github.com/RoushanKhalid/DIU_SWE_Career_Hub/pull/3   

---

## 📌 How to Run Locally  

```bash
# Clone repository
git clone https://github.com/bringerofdarkness/DIU_SWE_Career_Hub.git

cd DIU_SWE_Career_Hub

# Create virtual environment
python -m venv venv
venv\Scripts\activate   # Windows

# Install dependencies
pip install -r requirements.txt

# Setup environment variables (.env)
GROQ_API_KEY=your_api_key
DB_HOST=localhost
DB_NAME=diu_swe_career_hub
DB_USER=postgres
DB_PASSWORD=your_password

# Run application
python app.py
```