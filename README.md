# Student Management App

A mobile application built with Flutter to help students manage their academic activities in one place. The app allows students to manage their courses, record attendance, keep track of assignments and view their academic information.

I developed this project to practise mobile application development and understand how different parts of an application work together, including the user interface, database and authentication.

## Features

### 1. User Authentication
Students can create an account and log in using their email and password. Passwords are hashed using bcrypt before being stored in the database.

### 2. Dashboard
The dashboard provides a summary of academic information, including total courses, attendance records and pending assignments.

### 3. Course Management
Students can add new courses, view existing courses, edit course details and delete courses.

### 4. Attendance Management
Students can record attendance for their courses and view attendance history. Records can be updated or deleted when needed.

### 5. Assignment Management
Students can add assignments, select a course, set due dates and update assignment status when work is completed.

### 6. Student Profile
Students can view their account information and log out of the application.

## Technology Used

| Technology | Purpose |
|---|---|
| Flutter | Mobile application development |
| Dart | Main programming language |
| SQLite | Local database |
| sqflite | Database operations |
| SharedPreferences | Storing login session information |
| bcrypt | Password hashing |
| VS Code | Development environment |
| Git and GitHub | Version control and project storage |

## Database

The application uses SQLite to store information locally on the device.

The database contains four main tables.

1. Users
2. Courses
3. Attendance
4. Assignments

Each student can manage their own courses, attendance records and assignments.

The application does not currently use a cloud database or a remote backend server.

## Project Structure

```text
student_management_app/
│
├── android/
│
├── docs/
│   ├── PROJECT_PLAN.md
│   └── SCREEN_DESIGN.md
│
├── lib/
│   ├── database/
│   │   └── app_database.dart
│   │
│   ├── services/
│   │   ├── auth_service.dart
│   │   ├── course_service.dart
│   │   ├── attendance_service.dart
│   │   └── assignment_service.dart
│   │
│   └── main.dart
│
├── test/
│
├── pubspec.yaml
├── pubspec.lock
└── README.md
```

## Installation and Setup

To run this project on your computer, you need Flutter and the Android development tools installed.

1. Clone the repository.

```bash
git clone https://github.com/osmanandeim-ux/student-management-app.git
```

2. Open the project folder.

```bash
cd student-management-app
```

3. Install the required packages.

```bash
flutter pub get
```

4. Run the application.

```bash
flutter run
```

Make sure an Android emulator or a connected Android device is available before running the application.

## Testing

The project includes a test folder for Flutter testing.

To run the available tests, use:

```bash
flutter test
```

## Future Improvements

There are a few areas that could be improved in future versions.

1. Cloud database and synchronisation.
2. Notifications for upcoming assignment deadlines.
3. University timetable integration.
4. Improved testing and error handling.
5. Weather information on the dashboard.

## Project Purpose

This project is part of my learning and development in mobile application development. It has helped me work with Flutter, Dart, SQLite, user authentication and GitHub version control.

I plan to continue improving the application as I gain more experience with software development.
