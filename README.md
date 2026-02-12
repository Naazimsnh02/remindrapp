<div align="center">

# 🔔 Remindr: Sync, Plan, Repeat.

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![RevenueCat](https://img.shields.io/badge/RevenueCat-E14C4C?style=for-the-badge&logo=revenuecat&logoColor=white)](https://www.revenuecat.com/)
[![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://www.android.com/)
[![iOS](https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=ios&logoColor=white)](https://www.apple.com/ios/)

> **Master your day, everywhere.**
> The only reminder app with true custom snooze, powerful recurrence rules, and instant cross-device sync.

</div>

---

## 📺 Demo Video

[![Watch the Remindr Demo](https://img.youtube.com/vi/AMHI5QKjHWk/maxresdefault.jpg)](https://youtu.be/AMHI5QKjHWk)

[Click here to watch the full demo on YouTube](https://youtu.be/AMHI5QKjHWk)

---

## 🚀 About The Project

### 💡 Inspiration

Switching phones shouldn't mean losing your reminder system. Today’s reminder apps are either platform-locked, lack advanced recurrence, fail to clear notifications across devices in real-time, or break under poor network conditions.

**Remindr** is a cross-platform reminders app designed for professionals, students, and families who need more than basic functionality: a system that works reliably across devices — online or offline.

### 🌟 Key Features

#### **Core Reminder Features**
*   **🔔 Smart Custom Snooze**: Custom snooze intervals directly from notifications (e.g., "in 22 minutes"), eliminating arbitrary time constraints.
*   **📅 Advanced Recurrence**: Support for complex patterns including "Every 3 days," "Second Tuesday of the month," and "Weekdays only."
*   **📎 Subtasks & Attachments**: Break down complex reminders into actionable steps and attach relevant files, photos, or documents directly to reminders.

#### **Sync & Reliability**
*   **🔄 True Real-Time Sync**: Complete a reminder on one device and see it update instantly across all platforms—even clearing the notification from other devices' screens.
*   **🔌 Offline-First Architecture**: Full functionality without internet connectivity, with automatic sync when connection is restored.

#### **Organization & Discovery**
*   **🏷️ Tags & Categories**: Flexible organization system allowing users to categorize and filter reminders across multiple dimensions.
*   **📅 Multiple Views**: Switch between daily, weekly, monthly, and agenda views to visualize reminders in the format that matches your workflow.
*   **� Insights Dashboard**: Analytics showing completion patterns, productivity trends, and reminder distribution to help users understand and optimize their habits.

---

## 📱 How to Access (Tryout Link)

This application is currently in **Internal Testing** and will be **released soon**.

Please stay tuned for the public release on the App Store and Google Play Store.

---

## 🛠️ Tech Stack

We chose **Flutter** for true cross-platform development with a single, maintainable codebase:

*   **Front-End**: [Flutter](https://flutter.dev) with [Riverpod](https://riverpod.dev) for predictable state management and GoRouter for declarative navigation.
*   **Backend**: [Supabase](https://supabase.com) provides authentication, real-time database capabilities, and secure storage.
*   **Local Database**: [Drift (SQLite)](https://drift.simonbinder.eu/) ensures offline functionality and local data persistence.
*   **Monetization**: [RevenueCat](https://www.revenuecat.com/) manages cross-platform subscription infrastructure and entitlement logic.
*   **Sync Engine**: Custom-built synchronization system with conflict resolution and offline queue management.
*   **Notifications**: `flutter_local_notifications` + Firebase Cloud Messaging (FCM).
*   **Analytics**: Mixpanel / PostHog.

---

## 🏗️ Architecture Highlight

The project follows strict **Clean Architecture** principles to ensuring separation of concerns and maintainability:

1.  **Presentation Layer**: UI logic and widgets, using Riverpod for state management.
2.  **Domain Layer**: Pure business logic, entities, and use cases (No Flutter dependencies).
3.  **Data Layer**: Repository implementations handling data from Local (Drift) and Remote (Supabase) sources.

**Sync Strategy:**
*   **Local-First**: All data is written to the local SQLite database first for instant UI response.
*   **Background Sync**: A background service synchronizes local changes with Supabase when online.

---

## ⛰️ Challenges & Accomplishments

### Challenges We Ran Into
*   **Building a robust sync engine**: Implementing offline-first architecture with real-time synchronization and intelligent conflict resolution required designing a queue system that tracks all changes with timestamps and resolves conflicts using last-write-wins logic.
*   **Cross-platform notification reliability**: Android's diverse ecosystem required extensive testing and platform-specific implementations to ensure notifications fire consistently and on time.
*   **Subscription management**: Cross-platform flows demanded careful configuration and thorough testing of purchase, restore, and entitlement flows.

### Accomplishments We're Proud Of
*   **Delivered true real-time sync**: Completing a reminder on one device updates all others instantly, including automatically clearing notifications.
*   **Custom Snooze Actions**: Accessible directly from system notifications on both iOS and Android.
*   **Complex Recurrence**: Built support for complex patterns while maintaining offline-first performance.

### What We Learned
*   **Local-first architecture** is foundational for building user trust and ensuring reliability.
*   **Synchronization complexity** scales exponentially with offline support and conflict resolution requirements.
*   **Platform-specific notification behavior** varies significantly across Android OEMs and requires targeted optimization.

---

## 🗺️ What's Next for Remindr

*   **🤝 Collaboration Features**: Shared reminder lists for families and teams with granular permissions.
*   **🖥️ Web Application**: Full-featured web client for desktop workflows.
*   **🧠 Intelligent Scheduling**: ML-powered suggestions for optimal reminder timing based on user patterns.
*   **🔒 Enhanced Privacy Controls**: Per-list visibility settings and optional local-only mode for sensitive reminders.

