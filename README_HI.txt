TERRARACER — ANDROID + iPhone CROSS-PLATFORM APP STARTER

Is package mein ek hi game codebase hai jise Capacitor ke through Android aur iOS dono app projects mein badla ja sakta hai. PWA files bhi shamil hain.

ABHI KYA HAI
- 3D driving prototype
- Jaipur, Agra, Delhi, Udaipur, Hyderabad aur Amritsar ke demo scenes
- Touch controls aur landscape layout
- PWA manifest/service worker
- Capacitor config for Android + iOS

YEH ABHI KYA NAHI HAI
- APK/IPA binary is ZIP mein pre-built nahi hai.
- Real India road network, GPS navigation, live traffic, multiplayer aur app-store publishing shamil nahi.
- Three.js CDN se load hota hai, isliye 3D game ke liye internet chahiye.

NATIVE APP BUILD KARNE KE LIYE
1. Computer par Node.js LTS aur Android Studio install karein. iOS ke liye Mac + Xcode zaroori hai.
2. Is folder mein terminal kholkar chalayein:
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
3. Android Studio mein Build > Build Bundle(s) / APK(s) se APK banayein.
4. iPhone ke liye Mac par:
   npx cap add ios
   npx cap sync ios
   npx cap open ios
   Xcode mein signing/provisioning set karke build karein.

IMPORTANT
- iOS app ko sign/build karne ke liye Mac aur Apple developer signing setup chahiye.
- Android APK build ke liye Android Studio wala computer chahiye.
- Sirf Android phone se signed native APK/IPA banana possible nahi hota; is package ko developer/computer build step chahiye.

PHONE PAR ABHI TEST
www folder ko HTTPS hosting par publish karke Android Chrome ya iPhone Safari mein kholein. Android: menu > Install app/Add to Home Screen. iPhone: Share > Add to Home Screen.
