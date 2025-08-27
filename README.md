## 📱 Mobile Development Environment Setup
## ✅  Objective
To set up and verify a functional mobile development environment using React Native with Expo, including installing Expo Go on a physical device for real-time testing.

This setup ensures a smooth, efficient, and cost-effective development workflow without relying on emulators.

## 🔧 Prerequisites Installed
Before proceeding with Expo Go, the following tools were successfully installed on my system:

Node.js (LTS)
v20.12.0
✅
npm
10.5.0
✅
VS Code
1.90.2
✅
Operating System
Ubuntu 23
✅

## 💡 Note: This setup also works seamlessly on Windows and Linux. 

📲 Installing Expo Go on Physical Device
Why Expo Go?
Expo Go allows developers to:

Run React Native apps instantly on physical devices.
Test UI, navigation, and basic functionality without building native binaries.
Avoid high hardware costs associated with running multiple device emulators.
Get immediate feedback during development via live reload.
It supports both iOS and Android, making it ideal for cross-platform development.

## Step-by-Step Installation
Visited the official Expo Go page:
🔗 https://expo.dev/go
Selected the latest SDK version (currently SDK 50 as of 2025).
Installed Expo Go app:
Device: iPhone 13 (iOS)
Action: Opened App Store → Searched "Expo Go" → Downloaded and installed.
⬇️ App Store Link
(For Android: Installed from Google Play Store using this link )
Launched Expo Go:
Opened the app.
Chose to Sign in with GitHub (alternative: Email or Google).
Successfully logged in with existing Expo account.
Tested Connection:
Created a test project locally:
bash



## npx create-expo-app TestApp --template typescript
cd TestApp
npx expo start
Scanned the QR code displayed in the terminal using Expo Go.
App loaded successfully on the phone within seconds.
🖼️ Screenshot of Setup (Optional but Recommended)
If submitting visually:
Expo Go - App Running on iPhone

Caption: TestApp running on iPhone 13 via Expo Go 


## ⚠️ Challenges Faced
Initially, camera permission was denied when scanning QR code
Enabled camera access in iPhone Settings > Privacy > Camera > Expo Go
Hot reload not working after first load
Restarted dev server with
npx expo start --clear
Slow network on public Wi-Fi
Switched to stable home network for reliable connection between laptop and phone

✅ Verification: Is Everything Working?
Can create a new Expo project?
✅ Yes
Does
npx expo start
launch dev server?
✅ Yes
Can scan QR code with Expo Go?
✅ Yes
Does app render on physical device?
✅ Yes
Is live reload functional?
✅ Yes (after file save, updates appear instantly)

✅ Development environment is fully operational.

🛠️ Next Steps
With the environment set up:

Begin building the first screen based on the provided mockup.
Implement navigation using React Navigation.
Apply styling with NativeWindCSS.
Ensure all code is written in TypeScript.
## 🙌 Conclusion
Setting up Expo Go has enabled me to test mobile applications directly on my physical device, ensuring responsive design and real-world performance from day one. This lightweight, powerful workflow eliminates the need for heavy emulators and streamlines development.

I am now ready to proceed with confidence into the next phase of mobile app development!