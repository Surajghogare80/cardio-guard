# 🧠 CardioGuard Simulation and Monitoring System

A React-based physiological simulation system that models real-time body responses during different workouts by tracking **Heart Rate (HR), SpO₂ (oxygen levels), and Fatigue**.

---

## 🚀 Overview

CardioGuard is inspired by modern wearable fitness systems, but instead of using hardware sensors, it uses a **software simulation engine** to generate realistic physiological data.

The system simulates how the human body behaves under different physical activities and helps determine whether the condition is **normal, at risk, or critical**.

---

## 🏋️ Supported Workouts

Each workout has its own physiological behavior model:

- 🏃 Running → High heart rate, fast fatigue (cardio-driven)
- 🚴 Cycling → Leg-dominant fatigue, moderate HR
- 🏊 Swimming → Oxygen-driven fatigue with SpO₂ fluctuations
- 🏋️ Gym → Set-based muscle fatigue with rest cycles
- 🤸 Calisthenics → Continuous full-body endurance fatigue

---

## ⚙️ Core Features

### 🔬 Real-Time Simulation
- Updates vitals at regular intervals
- Continuous execution until stopped

---

### ❤️ Heart Rate Simulation
- Gradual rise (warm-up)
- Stable plateau (active phase)
- Sharp spikes (peak)
- Controlled recovery (cooldown)

---

### 🫁 SpO₂ (Oxygen) Modeling
- Stable in most workouts
- Dynamic fluctuations in swimming (breathing constraint simulation)

---

### 🔥 Advanced Fatigue System

Fatigue is calculated using multiple factors:

- Cardio fatigue (heart + oxygen stress)
- Muscle fatigue (load & effort)
- Leg fatigue (cycling-specific)

#### Key Mechanics:
- Intensity-based scaling
- Threshold-based acceleration (fatigue increases faster after limits)
- Workout-specific behavior
- Delayed fatigue response

---

### ⚠️ Scenario Simulation

Simulate abnormal conditions:

- 🔺 Heart rate spike
- 🫁 Oxygen drop
- ⚠️ Overtraining
- 🔄 Irregular heart rate

---

### 🎛️ Controls

- Select workout type
- Adjust intensity
- Change phase (warm-up, active, peak, cooldown)
- Toggle scenarios
- Start / Stop simulation
- Reset simulation

---

##  Project Structure

## 🔄 Data Flow Architecture
User Input  
→ Controls (UI)  
→ useSimulation Hook  
→ Workout Simulation  
→ Fatigue + Scenario Processing  
→ State Update  
→ UI Display  

Cycle repeats every few seconds.

---

## 🧠 Core Logic

All simulation logic is handled inside:

### Simulation includes:
- State management (HR, SpO₂, fatigue, etc.)
- Simulation loop using `useEffect`
- Workout-specific simulation functions
- Scenario handling
- Reset system

---

## 🔄 Simulation Phases

Each workout follows realistic phases:

1. 🟢 Warm-up → gradual activation  
2. 🟡 Active → steady performance  
3. 🔴 Peak → maximum stress  
4. 🔵 Cooldown → recovery  

---

## 📊 Output Metrics

- Heart Rate (BPM)
- SpO₂ (%)
- Fatigue Level

---

## 🚧 Future Enhancements

- 🟢🟡🔴 Risk Detection System (Safe / Warning / Danger)
- 📈 Real-time graphs and analytics
- 🚨 Emergency alert system (hospital notification)
- 🧠 Smart recommendations based on fatigue
- 📱 Mobile responsive UI

---

## 🛠️ Tech Stack

- React (Vite)
- JavaScript (Custom simulation logic)
- Bootstrap (UI)

---

## 🎯 Purpose

This project is designed for:

- Academic demonstration
- Understanding physiological modeling
- Exploring real-time simulation systems
- Fitness-tech experimentation

---

## ⚠️ Disclaimer

This is a **simulation-based system** and does not use real medical data.  

---
