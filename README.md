# Cloudy — Mental Wellness App
**Student:** Nur Arisya Hadhirah | A212009  
**Instructor:** Dr Nazatul Aini  
**SDG:** SDG 3 — Good Health and Well-Being

## About
Cloudy is a mental wellness Android app built with Jetpack Compose 
that helps users track mood, journal, meditate, and get 
weather-based comfort suggestions.

## Features
- 🧘 Mood tracking & journaling (Room Database)
- ☁️ Live weather + mood suggestions (Open-Meteo API)
- 🌸 Shake-to-calm panic relief (Accelerometer + affirmations.dev API)
- 🔥 Cloud backup (Firebase Firestore)
- 📔 Journal with edit/history
- 😴 Sleep guide & music player
- 11 screens total

## Tech Stack
- Kotlin + Jetpack Compose
- Room Database
- Firebase Firestore
- Retrofit2 (REST API)
- GPS / FusedLocationProvider
- Accelerometer (ShakeDetector)

## Setup
1. Clone this repo
2. Open in Android Studio
3. Add your `google-services.json` to `/app`
4. Run on emulator or physical device (min SDK 24)
