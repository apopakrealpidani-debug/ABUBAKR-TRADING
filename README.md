# ABUBAKR TRADING
Starter project for an Arabic/English black-and-gold trading dashboard.

Founder / brand owner: Abubakr Al-Baidani (أبوبكر البيضاني)

## Important
This is a prototype only. It does not connect to a broker, provide live market prices, accept deposits, or execute real trades. The order endpoint is intentionally disabled. Before any live financial service, obtain legal advice, appropriate licenses, a signed broker agreement, KYC/AML processes, security reviews, and country-by-country eligibility confirmation.

## Run locally
Requirements: Node.js 20+ and npm.

Terminal 1:
```bash
cd server
npm install
npm run dev
```

Terminal 2:
```bash
cd client
npm install
npm run dev -- --host 0.0.0.0
```
Open the Vite URL shown in the terminal (normally http://localhost:5173).

## Android
The client can later be wrapped with Capacitor, but this ZIP is source code, not an APK. Android APK generation requires Android SDK, Gradle and a compatible JDK, typically via Android Studio or a cloud build service.
