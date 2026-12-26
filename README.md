# Campus Home: Apartment Reservation

A bilingual Arabic and English app that helps university students find and reserve housing, and helps owners manage their rooms. It is my graduation project, rebuilt with Flutter and Firebase.

**[Open the live app](https://apartment-reservation-ap-d7a35.web.app/)**

<p align="center"><img src="docs/images/sign-in.png" width="320" alt="Campus Home sign-in screen with email, password and language switch" /></p>

## Features

**For students**

- Search apartments and rooms
- Send and cancel reservation requests
- Chat with the owner and get in-app notices
- See reservation dates in a calendar
- Review a stay after it starts

**For owners**

- Add and edit apartments and rooms with photos
- Approve or decline requests
- Follow reservations from a dashboard and calendar

Both sides work in Arabic (right to left) and English.

## Built with

| Part | Tools |
| --- | --- |
| App | Flutter, Dart, Riverpod, GoRouter |
| Accounts and data | Firebase Authentication, Cloud Firestore |
| Photos | Supabase Storage |
| Local backend demo | Firebase Functions and emulators |

Access is checked by role in the app routes and by Firestore security rules.

## Run it locally

You need Flutter 3.35 or newer, Node.js 22, Java 21, the Firebase CLI and Chrome.

```powershell
git clone https://github.com/YazanNazzal/apartment_reservation_app.git
cd apartment_reservation_app
.\scripts\prepare.ps1
npm install --prefix functions
```

Then use three terminals:

```powershell
.\scripts\start-emulators.ps1   # 1. keep this running
.\scripts\seed-demo.ps1         # 2. add sample data once
.\scripts\run-demo.ps1          # 3. open the app in Chrome
```

The demo uses made-up accounts and data that exist only in the local emulator. The [development guide](docs/DEVELOPMENT.md) lists them and explains the Firebase, Android and testing setup.

## Documentation

- [Development guide](docs/DEVELOPMENT.md)
- [Requirements](docs/REQUIREMENTS.md)
- [Data model and security](docs/SCHEMA.md)
- [Firebase setup](docs/FIREBASE_SETUP.md)
- [Photo storage setup](docs/SUPABASE_IMAGES.md)
- [Test results](docs/TEST_RESULTS.md)
- [Assumptions](ASSUMPTIONS.md)

## Limits

- Payments, renewals after payment, and reviews work as a demonstration in the local version only. No real money is handled.
- Push notifications are not sent in the live version. Notices appear inside the app.
- iOS builds need macOS and Xcode.

## Author

Yazan Nazzal: [Portfolio](https://yazan-nazzal.vercel.app/) | [LinkedIn](https://www.linkedin.com/in/yazan-nazzal-dev/)
