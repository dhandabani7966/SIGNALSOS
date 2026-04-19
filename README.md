# 🛡️ SignalSOS - Your Personal Safety Guardian

SignalSOS is a premium Android application designed to detect accidents (falls and vehicle crashes) in real-time and automatically alert emergency contacts. Built with reliability and performance in mind, it operates entirely in the background to ensure you are never alone in a crisis.

## 🚀 Key Features

*   **24/7 Background Monitoring**: Operates as a persistent Foreground Service. Even if the app is closed or the phone is locked, the sensors stay active.
*   **Intelligent Accident Detection**: Uses advanced accelerometer analysis to distinguish between normal movement and severe impacts or falls.
*   **Automated SMS Alerts**: Sends your precise GPS location via Google Maps link to up to 3 emergency contacts.
*   **Fullscreen Emergency Alert**: After SMS is sent, a fullscreen alert screen appears with a looping alarm — the user can choose to **CALL** their primary contact or **EXIT**.
*   **Detection History**: A detailed log of all past events, including timestamps, detection types (FALL/CRASH), and the success status of alerts.
*   **Smart Sensitivity**: A user-adjustable slider (30-100) to fine-tune the detection engine to your specific needs.
*   **Premium UI/UX**: Features smooth Lottie animations, glassmorphism-inspired dialogs, and a clean dark-themed interface.

## 🛠️ The Workflow

### 1. Monitoring Phase
When you tap **START MONITORING**, a 1-second Lottie animation plays to confirm activation. The `AccidentDetectionService` starts, displaying a persistent notification in your status bar.

### 2. Detection Phase
The app continuously monitors G-force and speed.
*   **Impact Detected**: If a high G-force event occurs, the app starts a "stillness check."
*   **Emergency Triggered**: If the user remains still for 5 seconds after an impact, a 30-second countdown begins with an audible siren and vibration.

### 3. Alert Phase
If the countdown is not cancelled by the user:
1.  **SMS Sequence**: The app fetches the current GPS coordinates and sends a maps link to up to 3 emergency contacts.
2.  **Fullscreen Emergency Alert**: A fullscreen `EmergencyAlertActivity` launches with a looping alarm, vibration, and pulsing red indicator.
3.  **User Choice**:
    *   **📞 CALL** — Immediately dials the primary emergency contact, stops the alarm.
    *   **EXIT** — Dismisses the alert, stops the alarm, and resumes monitoring.

## 📱 Tech Stack

*   **Language**: Java
*   **Architecture**: Service-based Background Architecture
*   **Sensors**: Accelerometer (G-force analysis)
*   **Location**: GPS + Network Provider
*   **UI Components**: RecyclerView (with delete animations), Lottie (Animations), Custom Constraint Layouts
*   **Permissions**: SMS, Call, Fine Location, Post Notifications, Foreground Service

---
Developed with ❤️ by the SignalSOS Team.
