# Mouth — Sign and Voice Communication 🤟🗣️

**Built for the Scaler × Wispr Flow Hackathon ("India Runs on Voice" — Everyday Access Track)**

## Live Demo
* **Live App URL:** https://static-web-project-02ao.bolt.host

## Overview
**Mouth** is a real-time, two-way communication web application that bridges the gap between hearing/speaking people and Deaf or non-speaking individuals in India. Designed for everyday public and medical interactions, it turns any smartphone or browser into an instant accessibility bridge—no human interpreter required.

## How It Works
1. **Voice-to-Sign (Hearing User → Non-Speaking User):** 
   A speaking person taps the microphone (or types) in their preferred language. **Mouth** transcribes the speech in real time, extracts key intent words, and displays clear visual sign guides and gesture instructions.
2. **Sign-to-Voice (Non-Speaking User → Hearing User):** 
   A non-speaking user either shows hand signs to the live camera (powered by MediaPipe hand tracking) or taps quick-context visual sign cards. **Mouth** immediately converts the gesture into spoken audio using Text-to-Speech.

## Key Features
* **Multi-Language Support:** Supports **English (EN)**, **Hindi (हिं)**, **Telugu (తె)**, and **Tamil (த)** for Indian regional accessibility.
* **Two-Way Real-Time Translation:** Seamless back-and-forth conversation flow between speaking and non-speaking users.
* **Zero-Install Web App:** Runs directly in mobile and desktop browsers with no login required.
* **Accessibility Disclaimer:** Includes clear guidance noting that sign guides are simplified drawings and regional Indian Sign Language varies.

## Built with Wispr Flow
This prototype was architected, prompted, and iterated rapidly using **Wispr Flow's** hands-free voice dictation workflow.

## Tech Stack
* **Frontend:** HTML5, CSS3, Vanilla JavaScript (Single-file portable architecture)
* **Voice Input & Output:** Web Speech API (`SpeechRecognition` & `speechSynthesis`)
* **Computer Vision / Hand Tracking:** MediaPipe HandLandmarker


## Run with Docker

Start the application locally with one command:

```bash
docker build -t mouth-app . && docker run -p 8080:80 mouth-app
```

Open `http://localhost:8080` in your browser to view the app.
