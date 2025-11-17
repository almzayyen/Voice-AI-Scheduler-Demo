# Voice-AI-Scheduler-Demo

A simple but powerful **Voice AI scheduling assistant** built with **Retell AI**, deployed on **Railway**, and integrated directly with **Google Calendar**.  
This assistant can **schedule events, find available time slots, and cancel appointments** — all through natural conversation.

---

## 🎥 Demo Video

Experience the assistant in action:

> **🔗 Loom Demo:**  
> [**Watch the full demo on Loom →**](https://www.loom.com/share/bc784f1173524135be731f0ef1d08d86)

Or embed directly in GitHub (replace the link with yours):

---

## 🚀 Overview

The **Voice-AI Scheduler** acts like a personal assistant that can manage your calendar through conversational AI.  
It connects to **Google Calendar APIs** to perform:

- 🗓️ Create events / schedule meetings  
- 🔍 Check availability  
- ❌ Cancel events  
- 🧠 Real-time conversational logic powered by Retell AI  
- 🌐 Hosted on Railway.app for easy deployment  

---

## 🧠 Key Features

| Feature | Description |
|--------|-------------|
| **Voice Interaction** | Talk to the assistant naturally—powered by Retell AI’s real-time LLM voice engine. |
| **Google Calendar Integration** | Full CRUD access to user events. |
| **Smart Time Slot Checking** | Finds open time blocks instantly. |
| **Flexible Deployment** | Lightweight backend deployed on Railway. |
| **Easy to Configure** | Simple environment variable setup + webhook callbacks. |

---

## 🏗️ Architecture
User ↔ Retell AI (Voice Engine)
                ↕
         Scheduler Backend (Railway)
                ↕
          Google Calendar API

## ⚙️ Tech Stack

- **Retell AI** – Real-time conversational voice model  
- **Node.js / Express** – Backend logic  
- **Google Calendar API** – Scheduling operations  
- **Railway.app** – Deployment & hosting  
- **Loom** – Demo recording  


