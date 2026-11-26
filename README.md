# Smart Farmer – Flutter Android App

ಕನ್ನಡ ರೈತರಿಗಾಗಿ ಆಫ್‌ಲೈನ್ ಮೂಲ ಆವೃತ್ತಿ.

## ಒಳಗೊಂಡಿರುವ ಫೀಚರ್‌ಗಳು
- ಬೀಜದ ಪ್ರಮಾಣ ಲೆಕ್ಕ (ಎಕರೆ / ಹೆಕ್ಟೇರ್)
- ಬಳಕೆದಾರರು ನಮೂದಿಸಿದ ಶಿಫಾರಸು ಪ್ರಮಾಣದ ಆಧಾರದ ಮೇಲೆ ಗೊಬ್ಬರದ ಲೆಕ್ಕ
- ಕೃಷಿ ಖರ್ಚು, ಮಾರಾಟ ಮತ್ತು ಲಾಭ / ನಷ್ಟ ಲೆಕ್ಕ
- ನೀರಿನ ಆಳದ ಆಧಾರದ ಮೇಲೆ ನೀರಿನ ಪ್ರಮಾಣದ ಅಂದಾಜು
- ಮೂಲ ಕನ್ನಡ ಕೃಷಿ ಮಾಹಿತಿ

## ಅಗತ್ಯವಿರುವ ಸಾಫ್ಟ್‌ವೇರ್
- Flutter SDK
- Android Studio ಅಥವಾ VS Code
- Git

## ಮೊದಲ ಬಾರಿಗೆ Android project ರಚಿಸುವುದು
ಈ source archive ನಲ್ಲಿ Flutter app‌ನ Dart source ಇದೆ. Android platform scaffold ರಚಿಸಲು project folder ಒಳಗೆ ಮೊದಲು ಈ command ಚಲಾಯಿಸಿ:
```bash
flutter create . --platforms=android
```

## ಕಂಪ್ಯೂಟರ್‌ನಲ್ಲಿ ಚಾಲನೆ
```bash
flutter doctor
flutter pub get
flutter run
```

## APK ನಿರ್ಮಾಣ
```bash
flutter build apk --release
```

APK ಇಲ್ಲಿ ಸಿಗುತ್ತದೆ:
`build/app/outputs/flutter-apk/app-release.apk`

## GitHub ಗೆ push ಮಾಡುವುದು
GitHub ನಲ್ಲಿ ಖಾಲಿ repository ರಚಿಸಿ. ನಂತರ ಈ project folder ಒಳಗೆ:
```bash
git init
git add .
git commit -m "Initial Smart Farmer Flutter app"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

## ಲೆಕ್ಕಾಚಾರದ ಸೂತ್ರಗಳು
- ಬೀಜ / ಗೊಬ್ಬರ: ವಿಸ್ತೀರ್ಣ × ಪ್ರತಿ ಘಟಕಕ್ಕೆ ನಮೂದಿಸಿದ ಪ್ರಮಾಣ
- ಮಾರಾಟ: ಇಳುವರಿ (ಕೆ.ಜಿ.) × ಪ್ರತಿ ಕೆ.ಜಿ. ಬೆಲೆ
- ಲಾಭ / ನಷ್ಟ: ಮಾರಾಟದ ಮೊತ್ತ − ಒಟ್ಟು ನಮೂದಿಸಿದ ಖರ್ಚು
- ನೀರು: ವಿಸ್ತೀರ್ಣ (ಚದರ ಮೀಟರ್) × ನೀರಿನ ಆಳ (ಮೀಟರ್); 1 ಘನ ಮೀಟರ್ = 1000 ಲೀಟರ್

## ಮುಖ್ಯ ಸುರಕ್ಷತಾ ಸೂಚನೆ
ಗೊಬ್ಬರದ ಕ್ಯಾಲ್ಕುಲೇಟರ್ ಶಿಫಾರಸು ನೀಡುವುದಿಲ್ಲ; ಬಳಕೆದಾರರು ಮಣ್ಣಿನ ಪರೀಕ್ಷೆ ಅಥವಾ ಕೃಷಿ ತಜ್ಞರಿಂದ ಪಡೆದ ಪ್ರಮಾಣವನ್ನು ನಮೂದಿಸಿದಾಗ ಒಟ್ಟು ಪ್ರಮಾಣವನ್ನು ಮಾತ್ರ ಲೆಕ್ಕಿಸುತ್ತದೆ. ನೈಜ ಕೃಷಿ ಬಳಕೆಗೆ ಸ್ಥಳೀಯ ಕೃಷಿ ಇಲಾಖೆ / ಕೃಷಿ ವಿಜ್ಞಾನ ಕೇಂದ್ರದ ಮಾರ್ಗದರ್ಶನ ಪಡೆಯಿರಿ.

## ಮುಂದಿನ ಹಂತಗಳು
1. App icon ಮತ್ತು ಹೆಸರು / branding
2. ಕನ್ನಡ + ಇಂಗ್ಲಿಷ್ ಭಾಷಾ ಆಯ್ಕೆ
3. ರೈತರ ಬೆಳೆ-ವಾರು ದಾಖಲೆಗಳನ್ನು ಸಾಧನದಲ್ಲೇ ಉಳಿಸುವ ವ್ಯವಸ್ಥೆ
4. Firebase backup / login (ಬಳಕೆದಾರರ ಅನುಮತಿಯೊಂದಿಗೆ)
5. ಅಧಿಕೃತ ಮೂಲಗಳಿಂದ ಪರಿಶೀಲಿಸಿದ ಹವಾಮಾನ / ಮಾರುಕಟ್ಟೆ ಮಾಹಿತಿ
6. AdMob – ನೀತಿ ಮತ್ತು ಬಳಕೆದಾರ ಅನುಭವ ಪರಿಶೀಲಿಸಿದ ನಂತರ
