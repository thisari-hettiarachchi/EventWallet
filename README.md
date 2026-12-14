<img width="1672" height="941" alt="eventwallet" src="https://github.com/user-attachments/assets/63b229a1-d3a0-4e28-9727-9909e4c7e842" />


## 🎉 EventWallet – Your All-in-One Event Planning & Booking App

EventWallet is a Flutter-based event-planning application designed to make organizing events easier and more convenient. It connects event clients with professional service providers, allowing users to plan events, manage budgets, discover services, send booking requests, and communicate through booking-linked chats.

With dedicated experiences for both clients and service providers, EventWallet brings event planning and service coordination together in one platform. 💙

## ✨ Key Features

### 🎊 Event Management
- Create, update, and manage personal events.
- Maintain guest lists and track event tasks.
- Organize event details in one place.
- Manage multiple events efficiently.

### 💰 Budget Management
- Add and manage event-related expenses.
- Track spending for individual events.
- Review expenses to stay within budget.

### 🔍 Service Provider Discovery
- Browse service providers by category.
- Explore services and detailed business profiles.
- View provider reviews and ratings.
- Save favourite providers for quick access.

### 📅 Booking Management
- Send booking requests to service providers.
- Track booking statuses and updates.
- Allow providers to review and manage incoming requests.
- Manage bookings through separate client and provider experiences.

### 💬 Booking-Linked Chat
- Dedicated chat conversations for individual bookings.
- Send and receive text messages.
- View recent messages and unread message counts.
- Access booking information alongside conversations.
- Keep communication organized by booking.

### 👥 User & Provider Accounts
- Register and sign in securely.
- Separate client and service provider experiences.
- Manage personal and business profiles.
- Upload and update profile images.

### ⭐ Reviews & Notifications
- Submit reviews for service providers.
- Receive booking-related notifications.
- Stay updated about incoming messages and booking activities.

### 📱 Cross-Platform Support
- Flutter-based user interface.
- Repository includes Android, iOS, Web, and Windows platform runners.
- Backend functionality depends on platform-specific configuration.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform application development |
| Dart | Application programming language |
| Firebase Authentication | User and provider authentication |
| Cloud Firestore | Database for application data |
| Supabase Storage | Profile image storage |
| image_picker | Image selection and uploading |
| flutter_screenutil | Responsive UI sizing |
| url_launcher | External URL handling |

## 📋 Prerequisites

Before running EventWallet, ensure you have:

- Flutter SDK compatible with the Dart constraint in `pubspec.yaml`.
- Dart SDK.
- Android Studio or Visual Studio Code.
- A configured Firebase project.
- Firebase Authentication and Cloud Firestore enabled.
- A configured Supabase project with a profile-image storage bucket.
- Platform-specific development tools for your target platform (e.g., Android Studio or Xcode).

## 🚀 Getting Started

Follow these steps to set up EventWallet locally.

### 1. Clone the Repository

```powershell
git clone <repository-url>
Set-Location EventWallet
```

### 2. Install Dependencies

```powershell
flutter pub get
```

### 3. Configure Firebase

Create a Firebase project and configure the platforms you intend to run.

- Enable Firebase Authentication.
- Enable Cloud Firestore.
- Add the required platform configuration files.

Examples:
- Android: `google-services.json`
- iOS: `GoogleService-Info.plist`

### 4. Configure Supabase Storage

EventWallet uses Supabase Storage for profile image uploads.

Configure the following:

- Supabase project URL.
- Supabase publishable/anon key.
- Storage bucket named `profile-images` or `profile_images`, matching the application configuration.
- Appropriate storage access policies.

**Security note:** Use build-time configuration for project credentials. Never commit privileged keys or unrestricted storage credentials to the repository.

### 5. Run the Application

Start the application on an available device or emulator:

```powershell
flutter run
```

To view available devices:

```powershell
flutter devices
```

To run on a specific device:

```powershell
flutter run -d <device-id>
```

> **⚠️ Windows Platform Note:** Firebase initialization is currently skipped for Windows development in `lib/main.dart`. Firebase-dependent features may therefore be unavailable on Windows until the required Firebase support is configured.

## 📁 Project Structure

EventWallet follows a feature-oriented Flutter architecture, separating application configuration, shared resources, features, services, and platform-specific runners.

```text
EventWallet/
│
├── lib/
│   │
│   ├── app/                         # Application configuration and routing
│   │
│   ├── core/                        # Shared styles, constants and widgets
│   │
│   ├── features/
│   │   │
│   │   ├── chat/                    # Booking chat inbox and conversations
│   │   │
│   │   ├── service_provider/        # Provider accounts, services,
│   │   │                            # bookings and dashboard
│   │   │
│   │   └── user/                    # Client accounts, events,
│   │                                # discovery and bookings
│   │
│   ├── services/                    # Firebase, booking, chat,
│   │                                # review and storage services
│   │
│   ├── navigation/                  # Application navigation
│   │
│   └── main.dart                    # Entry point and backend initialization
│
├── assets/
│   └── images/                      # Application image assets
│
├── test/
│   └── services/                    # Booking and chat service tests
│
├── android/                         # Android platform configuration
├── ios/                             # iOS platform configuration
├── web/                             # Web platform configuration
├── windows/                         # Windows platform configuration
│
├── pubspec.yaml                     # Dependencies and project configuration
└── README.md                        # Project documentation
```

## 🗄️ Firestore Database Structure

EventWallet uses Cloud Firestore to store and manage application data.

| Collection / Document | Description |
|---|---|
| `users` | Client profiles and user notifications |
| `service_providers` | Provider profiles, services, reviews, and notifications |
| `events` | Client events, including nested guest, task, and selected-service data |
| `bookings` | Booking requests and booking statuses |
| `booking_chats/{bookingId}` | Chat thread metadata, booking references, and unread counts |
| `booking_chats/{bookingId}/messages/{messageId}` | Individual text messages belonging to a booking conversation |

**Database security:** Configure Firestore security rules according to your application's authentication and authorization requirements before using real user data. The repository does not include a database export or production-ready backend security rules.

## 🧪 Testing

EventWallet includes focused service tests for booking and chat functionality.

**Run booking and chat service tests:**

```powershell
flutter test test\services\booking_service_test.dart test\services\chat_service_test.dart
```

**Run the complete test suite:**

```powershell
flutter test
```

## 🔐 Security & Deployment

Before deploying EventWallet or using real user information, consider the following:

- 🔑 Configure Firebase and Supabase credentials securely.
- 🚫 Never commit private credentials, service-role keys, or sensitive local configuration.
- 🛡️ Implement restrictive Firestore security rules.
- 📂 Configure appropriate Supabase Storage access policies.
- 👤 Validate authentication and authorization for client and provider operations.
- 🔒 Protect personal information and booking-related conversations.
- 🌐 Use HTTPS for deployed web applications.
- 📱 Verify platform-specific functionality before releasing builds.

## 🚀 Future Enhancements

Potential improvements to make EventWallet even more powerful:

- 💳 Integrated online payments and booking deposits.
- 📆 Advanced availability and scheduling management.
- 🔔 Real-time push notifications.
- 📊 Event budget analytics and expense reports.
- 🗺️ Location-based service provider discovery.
- 📸 Event galleries and media sharing.
- 🎟️ Digital invitations and RSVP management.

## 📄 License

Add your project's chosen license here. If the repository includes a `LICENSE` file, refer to that file for the applicable terms.

---

<div align="center">

### 🎉 Plan Better. Celebrate More. Connect Easily.

**Making every event easier to organize and every moment more memorable.** 💙

Built with ❤️ using Flutter.

</div>
