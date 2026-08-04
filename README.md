# 🎬 MovieFlix

> A sleek, native mobile movie browsing app built with **React Native** and **Expo**, powered by the TMDb API. Featuring a modern UI with smooth navigation, real-time search, and detailed movie views.

[![Expo](https://img.shields.io/badge/Expo-54.0.30-000020?style=flat&logo=expo)](https://expo.dev)
[![React Native](https://img.shields.io/badge/React_Native-0.81.5-61DAFB?style=flat&logo=react)](https://reactnative.dev)
[![NativeWind](https://img.shields.io/badge/NativeWind-4.2.1-06B6D4?style=flat&logo=tailwindcss)](https://nativewind.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9.2-3178C6?style=flat&logo=typescript)](https://www.typescriptlang.org)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

---

## ✨ Features

- 🎥 **Browse Popular Movies** – Discover trending and popular films on the home screen
- 🔍 **Real-Time Search** – Search for any movie with instant, debounced results
- 📱 **Bottom Tab Navigation** – Seamless switching between Home, Search, Saved, and Profile tabs
- 📄 **Movie Details** – View comprehensive information including runtime, release date, rating, genres, and production companies
- 💾 **Saved Movies** – Bookmark your favorite films for later (featured, ready for persistence)
- 🎨 **Modern UI** – Clean, responsive design with NativeWind (Tailwind CSS for React Native)
- ⚡ **Optimized Performance** – Debounced search, FlatList for efficient rendering, and smooth animations
- 🌐 **Cross-Platform** – Runs on iOS, Android, and web via Expo

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| **Framework** | React Native 0.81.5 + Expo 54.0.30 |
| **Language** | TypeScript 5.9.2 |
| **Navigation** | Expo Router 6.0.21 (file-based) + React Navigation Bottom Tabs 7.4.0 |
| **Styling** | NativeWind 4.2.1 + Tailwind CSS 3.4.19 |
| **API** | TMDb (The Movie Database) API |
| **HTTP Client** | *(Custom fetch hooks)* |
| **Gestures** | React Native Gesture Handler 2.28.0 |
| **Animations** | React Native Reanimated 4.1.1 |
| **Icons** | @expo/vector-icons 15.0.3 |

---

## 📁 Project Structure

```
MovieFlix-App/
├── app/                        # Expo Router (file-based routing)
│   ├── (tabs)/                 # Bottom tab navigator
│   │   ├── _layout.tsx         # Tab layout configuration
│   │   ├── index.tsx           # Home screen – popular movies
│   │   ├── search.tsx          # Search screen with debounced input
│   │   ├── saved.tsx           # Saved movies screen
│   │   └── profile.tsx         # User profile screen
│   ├── movies/
│   │   └── [id].tsx            # Dynamic movie detail route
│   ├── _layout.tsx             # Root layout
│   └── globals.css             # Global styles (NativeWind)
├── assets/                     # Images, fonts, and static assets
├── components/                 # Reusable UI components
│   ├── MovieCard.tsx           # Movie card component
│   └── SearchBar.tsx           # Search input component
├── constants/                  # App constants (icons, images, etc.)
│   ├── icons.ts
│   └── images.ts
├── services/                   # API and data fetching
│   ├── api.ts                  # TMDb API client
│   └── useFetch.ts             # Custom fetch hook with loading/error states
├── package.json                # Dependencies
└── README.md                   # Documentation
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18+ (LTS recommended)
- **npm** / **yarn** / **pnpm**
- **Expo CLI** – `npm install -g expo-cli`
- **iOS Simulator** (Mac) or **Android Emulator** – or the **Expo Go** app on your physical device

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/Alireza86510/MovieFlix-App.git
cd MovieFlix-App
```

2. **Install dependencies**

```bash
npm install
# or
yarn install
```

3. **Set up environment variables**

Create a `.env` file in the root directory and add your TMDb API key:

```env
EXPO_PUBLIC_TMDB_API_KEY=your_api_key_here
```

> Get a free API key from [TMDb](https://www.themoviedb.org/signup)

4. **Start the Expo development server**

```bash
npx expo start
```

5. **Run on your platform**

- Press `i` for iOS simulator
- Press `a` for Android emulator
- Press `w` for web browser
- Scan the QR code with **Expo Go** on your physical device

---

## 📦 Available Scripts

| Command | Description |
|---------|-------------|
| `npm start` | Start Expo development server |
| `npm run android` | Start on Android emulator |
| `npm run ios` | Start on iOS simulator |
| `npm run web` | Start on web browser |
| `npm run lint` | Run ESLint for code quality |
| `npm run reset-project` | Reset to blank Expo project |

---

## 🧩 Key Features in Detail

| Screen | Description |
|--------|-------------|
| **Home** | Displays a grid of popular movies with loading and error states |
| **Search** | Debounced search input that fetches results as you type |
| **Movie Details** | Shows title, release year, runtime, rating, vote count, genres, and production companies |
| **Saved** | Placeholder for bookmarked movies (ready for AsyncStorage integration) |
| **Profile** | User profile placeholder |

---

## 🔌 API Integration

This project uses the [TMDb API](https://developers.themoviedb.org/3) to fetch movie data.

### Endpoints Used

- `GET /movie/popular` – Fetch popular movies
- `GET /search/movie` – Search movies by query
- `GET /movie/{movie_id}` – Fetch detailed movie information

### Custom Hook

The `useFetch` hook handles loading, error, and data states, with support for manual refetching.

---

## 🤝 Contributing

Contributions are welcome! Feel free to submit a Pull Request.

1. **Fork** the repository
2. **Create your feature branch** (`git checkout -b feature/AmazingFeature`)
3. **Commit your changes** (`git commit -m 'Add some AmazingFeature'`)
4. **Push to the branch** (`git push origin feature/AmazingFeature`)
5. **Open a Pull Request**

---

## 👤 Author

**Alireza86510** – [GitHub Profile](https://github.com/Alireza86510)

---

## 🙏 Acknowledgments

- [TMDb](https://www.themoviedb.org/) for providing the movie database API
- [Expo](https://expo.dev/) for the incredible React Native toolchain
- [NativeWind](https://nativewind.dev/) for bringing Tailwind CSS to React Native

---

## 📄 License

This project is open source and available under the **MIT License**.

---

*Made with ❤️ by [Alireza86510](https://github.com/Alireza86510)*
