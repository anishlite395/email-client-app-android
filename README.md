📧 Email Client App

An Android-based Email Client application developed using Kotlin, Jetpack Compose, MVVM Architecture, Retrofit, and Hilt.

The application allows users to register, log in, manage their emails, send and receive messages, save drafts, schedule emails, and reply to existing emails through a backend API.

🚀 Features
🔐 Authentication
User registration with name, email, password, and location.
User login with email and password.
JWT-based authentication.
Secure token storage using TokenManager.
Logout functionality.
Form validation and error handling.
📥 Email Management
View inbox emails.
View sent emails.
View saved drafts.
View scheduled emails.
Open and read individual emails.
Mark emails as read.
Delete multiple selected emails.
✉️ Compose Email
Compose emails with recipient, subject, and message.
Send emails through backend APIs.
Save emails as drafts.
Edit previously saved drafts.
Schedule emails using date and time pickers.
↩️ Reply Functionality
Reply to received emails.
Automatically populate the recipient.
Automatically generate the reply subject.
Include the original email content.
Maintain email threading using Message-ID and References headers.
🛠️ Technology Stack
Technology	Purpose
Kotlin	Programming language
Jetpack Compose	Modern declarative UI
Material 3	UI components
MVVM Architecture	Application architecture
Navigation Compose	Screen navigation
Retrofit	REST API communication
OkHttp	HTTP client
Hilt	Dependency injection
Coroutines	Asynchronous operations
State Management	Compose mutableStateOf
TokenManager	Authentication token management
Gradle	Build automation
🏗️ Architecture

The application follows the MVVM (Model-View-ViewModel) architecture.

text
          UI Layer
             |
      Jetpack Compose
             |
         ViewModel
             |
       Repository
             |
        Retrofit
             |
       Backend APIs
             |
          Server

Main Layers

1. UI Layer

LoginScreen
RegisterScreen
MailboxScreen
EmailDetailScreen
ComposeEmailScreen
Reusable UI components

2. ViewModel Layer

AuthViewModel
LoginViewModel
MailboxViewModel
EmailDetailViewModel
ComposeViewModel
DraftsViewModel
ReplyEmailViewModel

3. Repository Layer

AuthRepository
InboxRepository
SentRepository
DraftsRepository
SendRepository

4. Data Layer

DTO classes
Retrofit API services
TokenManager
Backend API integration
📂 Project Structure
text
com.example.email_client_app
│
├── data
│   ├── dto
│   ├── local
│   │   └── TokenManager
│   ├── remote
│   │   ├── ApiService
│   │   ├── RetrofitClient
│   │   └── Routes
│   └── repository
│       ├── AuthRepository
│       ├── InboxRepository
│       ├── SentRepository
│       ├── DraftsRepository
│       └── SendRepository
│
├── ui
│   ├── components
│   │   ├── CustomField
│   │   └── PasswordField
│   │
│   ├── navigation
│   │   └── AppNavGraph
│   │
│   ├── screen
│   │   ├── LoginScreen
│   │   ├── RegisterScreen
│   │   ├── MailboxScreen
│   │   ├── EmailDetailScreen
│   │   └── ComposeEmailScreen
│   │
│   └── viewmodel
│       ├── AuthViewModel
│       ├── LoginViewModel
│       ├── MailboxViewModel
│       ├── EmailDetailViewModel
│       ├── ComposeViewModel
│       ├── DraftsViewModel
│       └── ReplyEmailViewModel
│
├── EmailClientApplication
└── MainActivity

⚙️ Installation and Setup
Prerequisites
Android Studio
Kotlin
Android SDK
JDK
Running backend server
Steps
Clone the repository:
bash
git clone <YOUR_REPOSITORY_URL>

Open the project in Android Studio.
Allow Gradle to sync.
Configure the backend API base URL in your Retrofit configuration.
Make sure the backend server is running.
Run the application on an Android emulator or physical device.
🔑 Authentication

The application uses token-based authentication.

Users register and log in through backend APIs.
The backend returns an authentication token.
The token is stored using TokenManager.
Authenticated API requests use the stored token.
Logout clears the stored token.
📱 Application Modules
Module	Description
Authentication	Registration and login
Inbox	Received emails
Sent	Sent emails
Drafts	Saved email messages
Scheduled	Scheduled email messages
Compose	Create and send emails
Reply	Reply to existing emails
🔮 Future Enhancements
Google authentication.
Apple authentication.
Forgot password functionality.
Push notifications for incoming emails.
Email attachments.
Search and filter emails.
Pagination for large inboxes.
Improved offline support.
👨‍💻 Development

Developed using modern Android development technologies, with a focus on clean architecture, reusable UI components, asynchronous API communication, and maintainable code.

Project: Email Client Android Application
Platform: Android
Language: Kotlin
UI Framework: Jetpack Compose
Architecture: MVVM
