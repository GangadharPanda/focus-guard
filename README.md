# FocusGuard

> **A mindful Android app that helps users reduce phone addiction by creating intentional smartphone usage habits.**

## Overview

FocusGuard is an Android application designed to reduce unconscious phone usage through behavioral nudges rather than punishment.

Instead of simply blocking applications, FocusGuard encourages users to become aware of their usage patterns and make intentional decisions before engaging with distracting apps.

The project follows a clean, scalable architecture and is built with production-quality coding standards.

---

## Vision

People rarely become addicted to a single application—they become addicted to **automatic behavior**.

FocusGuard aims to interrupt that automatic behavior with minimal friction, allowing users to regain control of their attention.

---

# Core Features

## Focus Mode

A strict focus session where only selected essential applications remain accessible.

Examples:

* Phone
* Messages
* Camera
* Clock
* User-defined emergency apps

All other applications are blocked until the focus session ends.

### Features

* Custom focus timer
* App blocking
* Emergency override
* Session summary

---

## Restricted Mode

A mindful mode that allows normal phone usage while detecting repetitive opening of distracting applications.

Example:

> You opened Instagram 7 times in the last 15 minutes.

Why are you here?

* Need something
* Bored
* Habit
* Stress

The goal is awareness rather than restriction.

---

# MVP Features

* Scan installed applications
* Categorize applications
* Focus Mode
* Restricted Mode
* Accessibility Service
* Overlay blocker
* Usage analytics
* Daily statistics
* Weekly insights

---

# Planned Features

* Scheduled focus sessions
* Daily goals
* Weekly reports
* Habit trends
* Cloud backup
* AI-powered usage insights
* Wear OS companion
* Home screen widgets

---

# Technology Stack

| Component            | Technology                        |
| -------------------- | --------------------------------- |
| Language             | Java 17                           |
| UI                   | Android Views + Material Design 3 |
| Architecture         | MVVM                              |
| Database             | Room                              |
| Dependency Injection | Hilt (planned)                    |
| Build Tool           | Gradle                            |
| Minimum SDK          | Android 8.0 (API 26)              |
| Target SDK           | Latest Stable Android SDK         |

---

# Project Structure

```text
com.gangadhar.focusguard

├── activities
├── adapters
├── database
│   ├── dao
│   ├── entity
│   ├── converter
│   └── AppDatabase
├── enums
├── repository
├── service
├── utils
├── viewmodel
└── widgets
```

---

# Development Roadmap

## Milestone 1

* Project setup
* Room database
* Installed app scanner
* App categorization

## Milestone 2

* Accessibility Service
* Foreground app detection

## Milestone 3

* Focus Mode
* Session timer
* App blocking
* Emergency override

## Milestone 4

* Restricted Mode
* Mindfulness popup
* Usage tracking

## Milestone 5

* Dashboard
* Analytics
* Weekly reports
* Settings

---

# Development Principles

* Clean Architecture
* SOLID Principles
* MVVM Pattern
* Repository Pattern
* Production-quality code
* Testable components
* Offline-first design

---

# Privacy

FocusGuard is designed with privacy as a core principle.

* No personal data is collected.
* No app usage data is uploaded by default.
* All analytics are stored locally on the device.
* Any future cloud synchronization will require explicit user consent.

---

# Status

🚧 **Under Active Development**

Current milestone:

**Milestone 1 – Project Foundation**

---

# License

This project is currently private.

A suitable open-source license (such as MIT or Apache 2.0) may be added in the future if the project is released publicly.
