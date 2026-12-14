
# 📧 Email Client Android Application

A feature-rich Email Client Android application built using **Kotlin, Jetpack Compose, MVVM Architecture, Retrofit, and Hilt**.

The application enables users to register, authenticate, send and receive emails, manage drafts, schedule emails, and reply to existing messages through backend REST APIs.

---

## 🚀 Features

### 🔐 Authentication
- User Registration
- User Login
- JWT-based Authentication
- Secure Token Management
- Logout Functionality
- Form Validation and Error Handling

### 📥 Email Management
- View Inbox Emails
- View Sent Emails
- Manage Draft Emails
- View Scheduled Emails
- Read Individual Emails
- Mark Emails as Read
- Delete Multiple Emails

### ✉️ Compose Email
- Compose Emails with Recipient, Subject, and Message
- Send Emails Through Backend APIs
- Save Emails as Drafts
- Edit Existing Drafts
- Schedule Emails Using Date and Time Picker

### ↩️ Reply Functionality
- Reply to Existing Emails
- Automatically Populate Recipient Address
- Automatically Generate Reply Subject
- Include Original Email Content
- Maintain Email Threading Using Message-ID and References Headers

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Kotlin | Programming Language |
| Jetpack Compose | Modern UI Development |
| Material 3 | UI Components |
| MVVM | Architecture Pattern |
| Navigation Compose | Screen Navigation |
| Retrofit | REST API Integration |
| OkHttp | HTTP Client |
| Hilt | Dependency Injection |
| Kotlin Coroutines | Asynchronous Programming |
| State Management | Compose State |
| TokenManager | Authentication Token Storage |
| Gradle | Build Automation |

---

## 🏗️ Application Architecture

The application follows the **MVVM (Model-View-ViewModel)** architecture to maintain separation of concerns and improve code maintainability.

```text
              UI Layer
                  |
           Jetpack Compose
                  |
              ViewModel
                  |
              Repository
                  |
             Retrofit API
                  |
             Backend Server
```

### Architecture Components

**1. UI Layer**
- LoginScreen
- RegisterScreen
- MailboxScreen
- EmailDetailScreen
- ComposeEmailScreen
- Reusable UI Components

**2. ViewModel Layer**
- AuthViewModel
- LoginViewModel
- MailboxViewModel
- EmailDetailViewModel
- ComposeViewModel
- DraftsViewModel
- ReplyEmailViewModel

**3. Repository Layer**
- AuthRepository
- InboxRepository
- SentRepository
- DraftsRepository
- SendRepository

**4. Data Layer**
- Data Transfer Objects (DTOs)
- Retrofit API Services
- TokenManager
- Remote API Integration

---

## 📂 Project Structure

```text
com.example.email_client_app/
│
├── data/
│   ├── dto/
│   ├── local/
│   │   └── TokenManager.kt
│   ├── remote/
│   │   ├── ApiService.kt
│   │   ├── RetrofitClient.kt
│   │   └── Routes.kt
│   └── repository/
│       ├── AuthRepository.kt
│       ├── InboxRepository.kt
│       ├── SentRepository.kt
│       ├── DraftsRepository.kt
│       └── SendRepository.kt
│
├── ui/
│   ├── components/
│   │   ├── CustomField.kt
│   │   └── PasswordField.kt
│   │
│   ├── navigation/
│   │   └── AppNavGraph.kt
│   │
│   ├── screen/
│   │   ├── LoginScreen.kt
│   │   ├── RegisterScreen.kt
│   │   ├── MailboxScreen.kt
│   │   ├── EmailDetailScreen.kt
│   │   └── ComposeEmailScreen.kt
│   │
│   └── viewmodel/
│       ├── AuthViewModel.kt
│       ├── LoginViewModel.kt
│       ├── MailboxViewModel.kt
│       ├── EmailDetailViewModel.kt
│       ├── ComposeViewModel.kt
│       ├── DraftsViewModel.kt
│       └── ReplyEmailViewModel.kt
│
├── EmailClientApplication.kt
└── MainActivity.kt
```

---

## ⚙️ Installation and Setup

### Prerequisites

- Android Studio
- Kotlin
- Android SDK
- JDK
- Running Backend Server

### Steps to Run

**1. Clone the repository**

```bash
git clone <YOUR_REPOSITORY_URL>
```

**2. Open the project**

Open the cloned project in Android Studio.

**3. Configure Backend API**

Update the API base URL in your Retrofit configuration to point to your backend server.

**4. Sync Gradle**

Allow Android Studio to download the required dependencies and complete Gradle synchronization.

**5. Run the application**

Connect an Android device or start an emulator and run the application.

---

## 🔑 Authentication Flow

The application uses token-based authentication.

1. User registers through the registration screen.
2. User logs in using email and password.
3. Backend validates the credentials.
4. Backend returns an authentication token.
5. TokenManager stores the token.
6. Authenticated API requests use the stored token.
7. Logout clears the stored authentication token.

---

## 📱 Application Modules

| Module | Description |
|---|---|
| Authentication | User registration and login |
| Inbox | Displays received emails |
| Sent | Displays sent emails |
| Drafts | Stores and manages draft emails |
| Scheduled | Displays scheduled emails |
| Compose | Creates and sends emails |
| Reply | Replies to existing emails |

---

## 🔮 Future Enhancements

- Google Authentication
- Apple Authentication
- Forgot Password Functionality
- Push Notifications
- Email Attachments
- Email Search and Filtering
- Pagination
- Offline Email Support

---

## 🎯 Project Objective

The main objective of this project is to develop a modern Android email client using Kotlin and Jetpack Compose while applying MVVM architecture, dependency injection, REST API integration, and asynchronous programming.

The project demonstrates practical implementation of modern Android development concepts and backend communication.

---

## 👨‍💻 Developer

**Project Name:** Email Client Android Application

**Platform:** Android

**Language:** Kotlin

**UI Framework:** Jetpack Compose

**Architecture:** MVVM

---
