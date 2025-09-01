# CA Syllabus Tracker

A Flutter application to track your progress through the Chartered Accountant (CA) syllabus. The app supports local database storage and can run on web, iOS, and Android platforms.

## Features

- **Multi-platform Support**: Runs on Web, iOS, and Android
- **Local Storage**: All data is stored locally using SharedPreferences
- **Progress Tracking**: Track completion of individual topics and sections
- **Search Functionality**: Search through topics and sections
- **Dark/Light Theme**: Automatic theme switching based on system preferences
- **Responsive Design**: Works on desktop, tablet, and mobile devices

## Getting Started

### Prerequisites

- Flutter SDK (latest stable version)
- Dart SDK
- For iOS: Xcode (macOS only)
- For Android: Android Studio and Android SDK

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd ca_syllabus_webapp
```

2. Install dependencies:
```bash
flutter pub get
```

## Running the App

### Web Platform

1. **Development Mode**:
```bash
flutter run -d web-server --web-port 8080
```
Then open your browser and navigate to `http://localhost:8080`

2. **Production Build**:
```bash
flutter build web
```
The built files will be in the `build/web` directory. You can serve these files using any web server.

### iOS Platform

1. **Simulator**:
```bash
flutter run -d ios
```

2. **Physical Device**:
   - Connect your iOS device
   - Open the project in Xcode
   - Configure signing and capabilities
   - Run: `flutter run -d <device-id>`

### Android Platform

1. **Emulator**:
```bash
flutter run -d android
```

2. **Physical Device**:
   - Enable USB debugging on your Android device
   - Connect the device
   - Run: `flutter run -d <device-id>`

## Building for Production

### Web
```bash
flutter build web --release
```

### iOS
```bash
flutter build ios --release
```

### Android
```bash
flutter build apk --release
# or for app bundle
flutter build appbundle --release
```

## Local Storage

The app uses `shared_preferences` for local storage, which works across all platforms:

- **Web**: Uses browser's localStorage
- **iOS**: Uses NSUserDefaults
- **Android**: Uses SharedPreferences

All data is stored locally on the device/browser and persists between app sessions.

## Project Structure

```
lib/
├── main.dart              # Main application entry point
├── splash_screen.dart     # Splash screen implementation
├── preferences_helper.dart # Local storage helper
└── custom progressor.dart # Custom progress indicator

assets/
├── penguin.png           # App icon
└── startup_image.jpeg    # Splash screen image

web/
├── index.html            # Web entry point
├── manifest.json         # Web app manifest
└── icons/               # Web app icons
```

## Dependencies

- `shared_preferences`: Local data storage
- `confetti`: Celebration animations
- `url_launcher`: External link handling
- `flutter_launcher_icons`: App icon generation

## Deployment

### Web Deployment

1. Build the web version:
```bash
flutter build web --release
```

2. Deploy the `build/web` directory to any web hosting service:
   - Firebase Hosting
   - Netlify
   - Vercel
   - GitHub Pages
   - Any static file hosting service

### Mobile App Stores

1. **iOS App Store**:
   - Build: `flutter build ios --release`
   - Archive in Xcode
   - Submit through App Store Connect

2. **Google Play Store**:
   - Build: `flutter build appbundle --release`
   - Upload to Google Play Console

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test on all platforms
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.
# CA_INTER_SYLLABUS_TRACKER
