# AI-Powered Sports Performance Web App

**Personalized training planner with AI-generated programs and dietician chatbot for athletes.**

Built for a young Belgian football talent recognized by the Minister of Sports.

## Overview

This web application combines a training calendar with two AI-powered features to help athletes optimize their performance:

1. **Smart Training Planner** -- Describe your weekly goals, and the AI generates a complete training program with detailed exercise descriptions
2. **AI Dietician Chatbot** -- A conversational assistant that learns about the athlete and provides personalized nutrition advice to optimize performance
3. **Interactive Calendar** -- Google Calendar-like interface with drag-and-drop, event editing, and rescheduling

## Features

### AI Training Program Generator
- Athlete describes what they want to work on this week
- AI generates a full week of training sessions
- Each session includes detailed exercise descriptions, sets, reps, and rest periods
- Sessions are automatically placed in the calendar at optimal times

### AI Dietician Chatbot
- Conversational interface for nutrition questions
- Learns about the athlete's profile, preferences, and restrictions over time
- Provides meal suggestions tailored to training schedule and performance goals
- Adapts recommendations based on upcoming training intensity

### Interactive Training Calendar
- Drag-and-drop event management (move sessions between days/time slots)
- Click on any session for detailed exercise descriptions
- Edit, reschedule, or delete sessions intuitively
- Weekly and daily views

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React, Next.js |
| **Backend** | Firebase (Firestore, Auth, Cloud Functions) |
| **AI Engine** | Genkit with Google Gemini |
| **Styling** | CSS Modules |

## Architecture

```
Athlete Input
("I want to work on speed and endurance this week")
        |
        v
  Genkit (Gemini) -- AI Processing
   /              \
  v                v
Training Plan    Dietician Chat
Generator        (contextual memory)
  |                |
  v                v
  Firebase Firestore
        |
        v
  React Calendar UI
  (drag-and-drop, edit, view)
```

## What I Learned

- **Prompt engineering** for structured output (training plans as JSON)
- **Genkit/Gemini integration** for production AI features
- **Real-time data sync** with Firebase for responsive UX
- **Complex UI interactions** (drag-and-drop calendar with state management)
- Building AI features that **learn and adapt** to individual users

---

*Note: Source code is proprietary. This repository serves as a project showcase.*

**Built by:** [Jym-Alexandre Nkana](https://github.com/PixisSensei) | Summer 2025
