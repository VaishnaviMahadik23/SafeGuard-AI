# SafeGuard AI – AI-Powered Real-Time Emergency Detection and Safety Assistence

## Overview

**SafeGuard AI** is an intelligent safety application designed to provide real-time emergency support using AI, location tracking, and instant alert systems.
It combines a **Flutter mobile app**, **Flask backend**, and **MongoDB database** to ensure user safety.

---

## Key Features

* **User Authentication**

  * Register/Login with Email & Password
  * Google Sign-In (Firebase)

* **User Profile Management**

  * Store personal details (Name, Phone, Address, Blood Group, Gender)
  * Edit & update profile anytime

* **Emergency Contacts**

  * Add, view, and delete contacts
  * Contacts linked to logged-in user

* **Live Location Tracking**

  * Sends real-time GPS location to backend
  * Generates Google Maps link during emergency

* **AI Emergency Detection**

  * Detects emergency (e.g., scream detection)
  * Automatically triggers alert system

* **Evidence Capture**

  * Captures images/video using camera
  * Stores evidence for safety tracking

* **Alert System**

  * Sends SMS + Email alerts to emergency contacts
  * Includes live location + evidence

* **Session Management**

  * Persistent login using SharedPreferences
  * Logout functionality included

---

## Project Architecture

```
Flutter App (Frontend)
        ↓
Flask API Server (Backend)
        ↓
MongoDB Database
        ↓
AI Modules (Camera + Detection)
        ↓
Alert Services (SMS + Email)
```

---

## Frontend (Flutter)

### Screens:

* Splash Screen (Logo Animation)
* Login Screen (Email + Google Login)
* Register Screen
* Home Screen
* Contacts Screen
* Map Screen
* Profile Screen (Edit + Logout)

### Tech Used:

* Flutter
* HTTP API Integration
* SharedPreferences (Session)
* Google Sign-In
* Firebase Auth

---

## Backend (Flask)

### Main APIs:

| API                | Method | Description                |
| ------------------ | ------ | -------------------------- |
| `/register`        | POST   | Register new user          |
| `/login`           | POST   | Login user                 |
| `/get-profile`     | GET    | Fetch user profile         |
| `/save-profile`    | POST   | Update profile             |
| `/save-contact`    | POST   | Add emergency contact      |
| `/get-contacts`    | GET    | Get user contacts          |
| `/delete-contact`  | POST   | Delete contact             |
| `/update_location` | POST   | Save GPS location          |
| `/api/alert`       | POST   | Trigger AI emergency alert |

---

## Database (MongoDB)

### Collections:

* `users`
* `contacts`
* `alerts`

---

## AI Modules

* Scream Detection (CNN Model)
* Audio Processing (MFCC)
* Camera Evidence Capture

---

## Alert System

* SMS Alerts (Twilio / API)
* Email Alerts
* Google Maps Location Link
* Evidence Attachment

---

## Authentication Flow

### Normal Login:

1. User registers
2. Data stored in MongoDB
3. Login → Session stored locally

### Google Login:

1. User signs in with Google
2. Data sent to backend
3. Auto register/login
4. Session saved

---

## Installation & Setup

### Frontend (Flutter)

```bash
flutter pub get
flutter run
```

---

### Backend (Flask)

```bash
pip install -r requirements.txt
python app.py
```

---

### MongoDB

* Install MongoDB
* Update connection in `mongo_db.py`

---

### Firebase (Google Login)

```bash
dart pub global run flutterfire_cli:flutterfire configure
```

---

## API Base URL

Update in Flutter files:

```
http://YOUR_IP:5000/
```

---

## Future Improvements

* Mobile push notifications
* Live emergency map
* Better AI detection models
* Cloud storage for evidence
* Police integration system

---

## Developed By

**Vaishnavi Shivaji Mahadik\n**
**Nilakshi Rameshwar Kuldhar\n**
**Vaibhav Ashok Kalwaghe\n**
**Kaveri Sunil Lute\n**
**Suraj Balu Kandalkar**
---

## GitHub

If you like this project, give it a on GitHub!

---

## License

This project is for educational and research purposes.
