# Mensa Meet App

Developed in 2024, this mobile application built with **Flutter** helps students coordinate lunch meetups at their university cafeteria (Mensa). Users can pick their campus, choose a specific spot on an interactive seating map, and set a date and time to meet up with fellow students.
Note: This project is currently a Proof of Concept. While the core UI and primary user flows are in place, several features are not fully integrated.

![Preview](Preview.png)

## Core Features

### Campus Selection
- **Multi-Campus Support:** Browse and select your specific university campus to view the corresponding Mensa location.
- **Location Filtering:** Automatically filters available seating layouts and active student meetups based on the chosen campus.

### Interactive Seating Map
- **Visual Floor Plan:** View the layout of tables and seats inside the selected Mensa.
- **Seat Selection:** Tap to claim a specific table or seat so friends and other students know exactly where to find you.

### Meetup Scheduling
- **Date & Time Picker:** Set the exact date and time window for your lunch break.
- **Student Coordination:** Share your scheduled meetup details (campus, table/seat, and time) so other students can join you.

## Running the Project

- **Android APK:** Install and run the precompiled `mensa-meet.apk` directly on your Android device.
- **From Source:** 
  1. Ensure you have the [Flutter SDK](https://flutter.dev) installed.
  2. Clone the repository and fetch dependencies:
     ```bash
     git clone <your-repo-url>
     cd mensa-meet-app
     flutter pub get
     ```
  3. Run the app on an emulator or connected device:
     ```bash
     flutter run
     ```

## Tech Stack

- **Framework:** Flutter (Dart)
- **Backend / Database:** *[Add your backend here, e.g., Firebase / Supabase / REST API]*
- **State Management:** *[Add your state management here, e.g., Provider / Riverpod / BLoC]*
