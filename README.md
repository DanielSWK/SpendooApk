# Spendoo

Spendoo is a mobile expense tracking application designed to help users record, organize, and monitor their personal finances. The application is built using Kotlin and Jetpack Compose, with Firebase serving as the backend to provide secure authentication and real-time cloud data storage.

## Project Overview

**Application Type:** Expense Tracker

**Target Users:**
- General public
- Students
- Employees
- Anyone who wants to manage personal finances

## Development Team

| Name | Student ID |
|------|------------|
| Kent Richi Korompis | 01082230028 |
| Daniel Sean Wesley Karamoy | 01082230044 |
| Pratama Gill Undap | 01082230033 |
| Joel Daniel Mark Wenas | 01082230031 |

## Features

### Firebase Integration

The application is integrated with Firebase to manage user authentication and cloud-based data storage. Using Firebase eliminates the need for a dedicated backend server while providing reliable and scalable real-time synchronization across devices.

Current implementation includes:
- Cloud-based data storage
- Real-time database synchronization
- Automatic data updates
- Secure user authentication

### User Registration

Spendoo provides a registration system that allows new users to create an account before accessing the application.

After registration:
- User credentials are securely managed through Firebase Authentication.
- Each account is assigned a unique user identifier.
- Users can log in and access their personal financial records.

### User-Specific Transaction Management

All financial transactions are associated with the authenticated user's account.

Each user can:
- Create transactions
- Update transactions
- Delete transactions
- View only their own transaction history

Transaction records are stored in Firebase Firestore and linked to the user's unique identifier (UID), ensuring data privacy and separation between accounts.

## Technology Stack

- Kotlin
- Jetpack Compose
- Firebase Authentication
- Firebase Cloud Firestore
- Android Studio

## Project Structure

```
Android Application
│
├── Authentication
│   ├── Sign Up
│   └── Login
│
├── Transaction Management
│   ├── Create Transaction
│   ├── Update Transaction
│   ├── Delete Transaction
│   └── View Transactions
│
└── Firebase
    ├── Authentication
    └── Cloud Firestore
```

## Installation

1. Clone the repository.

```bash
git clone https://github.com/your-username/spendoo.git
```

2. Open the project using Android Studio.

3. Add your Firebase configuration file:

```
app/google-services.json
```

4. Sync the Gradle project.

5. Build and run the application on an Android emulator or physical device.

## Development Progress

| Feature | Status |
|---------|--------|
| Firebase Integration | Completed |
| User Registration | Completed |
| User Login | Completed |
| User-Specific Transaction Storage | Completed |
| Transaction Management | In Progress |
| Dashboard and Analytics | Planned |
| Search Functionality | Planned |
| Data Export | Planned |

## Data Security

Spendoo uses Firebase Authentication to uniquely identify each user. Every transaction is stored using the authenticated user's UID, ensuring that users can only access their own financial records. This approach maintains data privacy while supporting secure cloud synchronization.

## Screenshots

Application screenshots can be placed in the `screenshots` directory.

```
screenshots/
├── splash.png
├── login.png
├── signup.png
├── home.png
├── add_transaction.png
└── profile.png
```

Example:

```markdown
## Login

![Login](screenshots/login.png)

## Home

![Home](screenshots/home.png)
```

## License

This project was developed for academic purposes as part of the Informatics undergraduate program at Universitas Pelita Harapan.
