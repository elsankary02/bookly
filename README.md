
<div align="center">

# 📚 BOOKLY

**A Book Discovery App Built with Flutter**

Explore books, discover different categories, search for titles, and view detailed book information with preview links — all in a clean dark-themed interface.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/images/bookly-dark.svg">
  <img alt="Bookly App Showcase" src="assets/images/bookly-light.svg" width="100%">
</picture>

![Flutter](https://img.shields.io/badge/Flutter-3.7.2+-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.7.2+-0175C2?logo=dart&logoColor=white)
![State Management](https://img.shields.io/badge/State%20Management-Cubit-blue)
![API](https://img.shields.io/badge/API-Google%20Books-4285F4?logo=google)

</div>

---

## ✨ Features

- **Book Discovery:** Explore featured and newest books.
- **Book Categories:** Browse books through different categories.
- **Book Search:** Search for books using the Google Books API.
- **Book Details:** View book information, authors, descriptions, ratings, and page counts when available.
- **Suggested Books:** Discover related book suggestions on the details screen.
- **Book Preview:** Open available book previews through an external browser.
- **External Links:** Open available book links using the device's browser.
- **Dark UI:** A consistent dark-themed reading and browsing experience.

## 🖼️ Screenshots

<div align="center">

![Bookly Screenshots](assets/images/bookly-screenshots.webp)

</div>

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Flutter & Dart | Cross-platform app development |
| Flutter Bloc / Cubit | State management |
| Dio | HTTP requests and API communication |
| Google Books API | Book data and search results |
| GetIt | Dependency management / Service Locator |
| GoRouter | App navigation and routing |
| Dartz | Functional error handling with Either |
| Equatable | Value equality |
| Cached Network Image | Network image caching |
| Google Fonts | Typography |
| URL Launcher | Opening external links |
| Android Intent Plus | Android external intents |

## 🏗️ Architecture

The project follows a feature-oriented structure and uses Cubit with the Repository Pattern to organize application logic and data access.

Main flow:

`UI → Cubit → Repository → API Service`

### Main Components

- **Presentation:** Screens, widgets, and Cubits.
- **Data:** API services and book data models.
- **Core:** Shared utilities, constants, routing, and repository abstractions.
- **Dependency Management:** GetIt for registering and accessing dependencies.

## 🌐 API Integration

Bookly uses the **Google Books API** to retrieve book information.

The app handles:
- Fetching featured books.
- Fetching newest books.
- Searching for books.
- Mapping API responses into application data models.
- Displaying available book metadata and cover images.

## 🚀 Getting Started

### Prerequisites

- Flutter SDK
- Dart SDK `^3.7.2`
- Android Studio or VS Code

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/elsankary02/bookly.git
   ```

2. Navigate to the project directory:

   ```bash
   cd bookly
   ```

3. Install dependencies:

   ```bash
   flutter pub get
   ```

4. Run the application:

   ```bash
   flutter run
   ```

## 📂 Project Structure

```text
lib/
├── Features/
│   ├── data/
│   │   ├── book_model/
│   │   └── services/
│   └── presentation/
│       ├── home_page/
│       ├── search_page/
│       └── book_details_page/
│
├── core/
│   ├── Function/
│   ├── constant/
│   └── repos/
│
├── app.dart
└── main.dart
```

## 👨‍💻 Developer

**Mohamed Ibrahim**

Flutter Developer

- GitHub: [@elsankary02](https://github.com/elsankary02)

---

<div align="center">

**Built with Flutter 💙**

</div>
