# 📸 SnapClass

SnapClass is an AI-powered smart classroom management system that automates attendance using **facial recognition** and **voice biometrics**. Built with **Streamlit**, the application provides an intelligent platform for teachers and students to manage subjects, enroll users, and record attendance securely.

🌐 **Live Demo:** https://snapclass-prakhar.streamlit.app/
🎨 **Project Landing Page:** https://ai-attendance-project-landing-eight.vercel.app/

---

# 🚀 Project Overview

Traditional attendance systems are manual, time-consuming, and vulnerable to proxy attendance. SnapClass solves these problems by combining **Artificial Intelligence**, **Computer Vision**, and **Audio Processing** to create a secure biometric attendance system.

The platform enables:

- 👤 Face-based attendance verification
- 🎙️ Voice-based identity verification
- 👨‍🏫 Teacher subject management
- 👨‍🎓 Student enrollment
- ☁️ Cloud database storage
- 📱 QR-based subject sharing
- 🔐 Secure authentication

---

# ✨ Features

## 👨‍🏫 Teacher Dashboard

Teachers can:

- Create and manage subjects
- Share subjects with students
- View enrolled students
- Conduct biometric attendance
- View attendance results

---

## 👨‍🎓 Student Dashboard

Students can:

- Join subjects
- Register face data
- Enroll voice samples
- Enroll/UnEnroll Subjects
- View attendance history

---

# 👤 Face Recognition System

SnapClass uses computer vision techniques to identify students.

Features:

- Face image enrollment
- Facial embedding generation
- Face matching
- Automated attendance marking

Technologies used:

- dlib
- face_recognition_models
- scikit-learn

---

# 🎙️ Voice Recognition System

SnapClass also supports voice-based verification.

Features:

- Voice sample enrollment
- Speaker embedding extraction
- Voice similarity comparison
- Audio-based attendance verification

Technologies used:

- Librosa
- Resemblyzer

---

# ☁️ Database & Authentication

The application uses **Supabase** as the backend database.

Capabilities:

- Store user information
- Manage subjects
- Maintain attendance records
- Synchronize application data

Security:

- Password hashing using bcrypt
- Secure credential management
- Environment-based secret handling

---

# 🏗️ System Architecture

```text
                    User
                      |
                      v
             Streamlit Interface
                      |
        ┌─────────────┴─────────────┐
        |                           |
        v                           v
 Teacher Dashboard          Student Dashboard
        |                           |
        └─────────────┬─────────────┘
                      |
                      v
              Biometric Pipeline
                      |
          ┌───────────┴───────────┐
          |                       |
          v                       v
 Face Recognition          Voice Recognition
 Pipeline                  Pipeline
          |                       |
          └───────────┬───────────┘
                      |
                      v
              Supabase Database
                      |
                      v
          Attendance Management System
```

---

# 🔄 Application Workflow

```text
User Registration
        |
        v
Biometric Enrollment
        |
        ├───────────────┐
        |               |
        v               v
 Face Capture       Voice Recording
        |               |
        v               v
 Feature Extraction
        |
        v
 Store Embeddings
        |
        v
 Attendance Verification
        |
        v
 Attendance Database Update
```

---

# 📂 Project Structure

```text
SNAPCLASS/
│
├── .streamlit/
│   └── secrets.toml              # Secret configuration credentials
│
├── .venv/                        # Python virtual environment (local only)
│
├── src/                          # Source code directory
│   │
│   ├── components/               # UI components and dialog wrappers
│   │   ├── dialog_add_photo.py
│   │   ├── dialog_attendance_results.py
│   │   ├── dialog_audio_enroll.py
│   │   ├── dialog_create_subject.py
│   │   ├── dialog_enroll.py
│   │   ├── dialog_share_subject.py
│   │   ├── dialog_voice_attendance.py
│   │   ├── footer.py
│   │   ├── header.py
│   │   └── subject_card.py
│   │
│   ├── database/
│   │   ├── config.py             # Database configuration
│   │   └── db.py                 # Database operations
│   │
│   ├── pipelines/
│   │   ├── face_pipeline.py      # Face recognition pipeline
│   │   └── voice_pipeline.py     # Voice processing pipeline
│   │
│   ├── screens/
│   │   ├── home_screen.py
│   │   ├── student_screen.py
│   │   └── teacher_screen.py
│   │
│   └── ui/
│       └── base_layout.py        # Global UI layout
│
├── .gitignore
├── app.py                        # Main Streamlit application
├── requirements.txt              # Dependencies
└── README.md
```

---

# 🛠️ Technologies Used

## 🌐 Frontend & Application Framework

- Streamlit

## 🧠 Machine Learning & Computer Vision

- dlib
- face_recognition_models
- scikit-learn

## 📊 Data Processing

- NumPy
- Pandas

## 🗄️ Database

- Supabase

## 🔐 Security

- bcrypt

## 🖼️ Image Processing

- Pillow

## 📱 QR Code Generation

- Segno

## 🎙️ Audio Processing

- Librosa
- Resemblyzer

---

# ⚙️ Installation & Setup

## 1. Clone Repository

```bash
git clone https://github.com/PrakharBarsainya/snapclass.git

cd snapclass
```

---

## 2. Create Virtual Environment

```bash
python -m venv .venv
```

Activate environment:

### Windows

```bash
.venv\Scripts\activate
```

### Linux / Mac

```bash
source .venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🔑 Configuration

Create:

```text
.streamlit/secrets.toml
```

Add required credentials:

```toml
SUPABASE_URL = "your_supabase_url"
SUPABASE_KEY = "your_supabase_key"
```

---

# ▶️ Run Application

Start the Streamlit application:

```bash
streamlit run app.py
```

The application will open in your browser.

---

# 📦 Requirements

Main dependencies:

```text
streamlit
numpy
pandas
scikit-learn
dlib-bin
face_recognition_models
supabase
bcrypt
segno
pillow
librosa
resemblyzer
```

---

# 🔮 Future Improvements

Possible improvements:

- 📱 Mobile application support
- 🎥 Real-time camera attendance
- 🧠 Advanced deep learning face models
- 📊 Attendance analytics dashboard
- 🔔 Notification system
- ☁️ Improved cloud scalability
- 🔐 Multi-factor biometric authentication

---

# ⭐ Project Highlights

| Feature | Implementation |
|---------|---------------|
| Web Framework | Streamlit |
| Face Recognition | dlib + face recognition models |
| Voice Recognition | Resemblyzer |
| Database | Supabase |
| Authentication | bcrypt |
| QR Generation | Segno |
| Image Processing | Pillow |
| Audio Processing | Librosa |

---

# 🤝 Contribution

Contributions are welcome!

Steps:

1. Fork the repository
2. Create a new branch
3. Make your changes
4. Commit changes
5. Open a pull request

---

# 👨‍💻 Author

**Prakhar Barsainya**

GitHub:

https://github.com/PrakharBarsainya

---

# 🙌 Acknowledgements

Inspired by research and development in:

- Computer Vision
- Face Recognition
- Speaker Recognition
- Machine Learning Applications
- AI-powered Education Systems

---

⭐ If you find SnapClass useful, consider giving the repository a star!