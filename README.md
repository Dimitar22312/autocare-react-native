# 🚗 AutoCare — Vehicle Maintenance Tracker

AutoCare is a cross-platform mobile application developed
with React Native and Expo.

The application helps vehicle owners manage their vehicles,
track service history, monitor maintenance schedules,
and receive reminders for upcoming maintenance tasks.

## 📱 Android APK

AutoCare is available as a standalone Android application
that can be installed without Expo Go.

### Download

- **[Download AutoCare APK](https://github.com/Dimitar22312/autocare-react-native/releases/download/v.1.0.0/AutoCare-v1.0.0.apk)**

- **[View Expo EAS Build](https://expo.dev/accounts/dimitar22312/projects/autocare-react-native/builds/cf58c2ba-8efe-47ad-8832-79292632b1e3)**

### Android Installation

1. Download the APK.
2. Open it on an Android device.
3. Allow installation if prompted.
4. Install and launch AutoCare.
5. Register or log in.

## Development Setup

### Requirements

- Node.js
- npm
- Expo CLI
- Expo Go or Android Emulator
- Supabase project

### Installation

Clone the repository:

```bash
git clone https://github.com/Dimitar22312/autocare-react-native.git
```

Navigate to the project:

```bash
cd autocare-react-native
```

Install dependencies:

```bash
npm install
```

Create a `.env` file in the project root:

```env
EXPO_PUBLIC_SUPABASE_URL=your_supabase_url
EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
```

Start the application:

```bash
npx expo start
```

Scan the QR code using Expo Go or run the application on an Android emulator.

## Functional Guide

### 1. Project Overview

**Application Name:** AutoCare

**Application Category / Topic:** Vehicle Maintenance

**Main Purpose:**

AutoCare helps users manage their vehicles, track service history, and receive maintenance reminders. It keeps vehicle information organized in one place.

### 2. User Access & Permissions

#### Guest (Not Authenticated)

- Available screens or actions: Login, Register.

#### Authenticated User

- Main sections / tabs: Home, Services, Reminders, Profile.
- Details screens: Vehicle Details.
- Create / Edit / Delete actions: Vehicles, service records, and reminders.

### 3. Authentication & Session Handling

#### Authentication Flow

1. The application checks for an existing session.
2. Supabase Authentication verifies the session.
3. Successful login or registration opens the main application.
4. Logout ends the session and returns to the authentication screens.

#### Session Persistence

- Session storage: Supabase Auth with Expo SecureStore.
- Automatic login: The existing session is restored when the application restarts.

### 4. Navigation Structure

#### Root Navigation Logic

- Guest users: Authentication Stack.
- Authenticated users: Main Application Stack.

#### Main Navigation

- Four Bottom Tabs: Home, Services, Reminders, Profile.

#### Nested Navigation

- Stack Navigator containing Bottom Tabs and Vehicle Details.

### 5. List → Details Flow

#### List / Overview Screen

- Displays registered vehicles.
- Users can select a vehicle to view its details.

#### Details Screen

- Navigation is triggered by selecting a vehicle.
- Route parameter: `vehicleId`.

### 6. Data Source & Backend

#### Backend Type

- Real backend: Supabase.
- Database: PostgreSQL.
- Authentication: Supabase Auth.
- Image storage: Supabase Storage.

### 7. Data Operations (CRUD)

#### Read (GET)

- Vehicles, services, and reminders are fetched from Supabase.

#### Create (POST)

- Users can add vehicles, service records, and reminders.

#### Update / Delete (Mutation)

- Users can edit and delete existing records.
- The UI refreshes after successful changes.

### 8. Forms & Validation

#### Forms Used

- Login Form
- Register Form
- Add/Edit Vehicle Form
- Service Form
- Reminder Form

#### Validation Rules

- Email: Required, valid email format.
- Password: Required, minimum length.
- Vehicle mileage: Required, valid non-negative number.

### 9. Native Device Features

#### Used Native Feature(s)

- Image Picker
- Local Notifications

#### Usage Description

- Image Picker: Select and upload vehicle photos.
- Notifications: Receive maintenance reminders.

### 10. Typical User Flow

1. Register or log in.
2. Add a vehicle.
3. View vehicle details and record maintenance.
4. Manage reminders and service history.

### 11. Error & Edge Case Handling

- Authentication errors: Error messages are displayed.
- Network or data errors: Loading and error states are handled.
- Empty or missing data: Empty-state messages are displayed.