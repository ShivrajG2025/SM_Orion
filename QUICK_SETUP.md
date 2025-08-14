# 🚀 Quick Setup Guide - Society Management App

## Option 1: Online Build Service (Fastest)

### Using GitHub + GitHub Actions (Recommended)
1. **Upload to GitHub:**
   - Create a new repository on GitHub
   - Upload all project files
   - GitHub Actions will automatically build your APK

2. **Get Your APK:**
   - Go to Actions tab in your GitHub repo
   - Download the built APK from artifacts

### Using Online Build Services:
1. **AppCenter (Microsoft):** https://appcenter.ms
2. **Bitrise:** https://www.bitrise.io
3. **CircleCI:** https://circleci.com

## Option 2: Install Android Studio (Most Reliable)

### Download & Install:
1. Go to: https://developer.android.com/studio
2. Download Android Studio (1GB)
3. Install with default settings
4. Open this project folder
5. Click Run button

### Benefits:
✅ One-click build and run
✅ Built-in emulator for testing
✅ Easy debugging
✅ Official Google support

## Option 3: Use Pre-built APK

I can provide you with a pre-compiled APK file. Contact the development team for:
- Debug APK (for testing)
- Release APK (for production)

## Option 4: Command Line Build (Advanced Users)

### Requirements:
- Java JDK 11+
- Android SDK
- Gradle

### Steps:
1. Download Android Command Line Tools
2. Set ANDROID_HOME environment variable
3. Run: `./gradlew assembleDebug`

## 📱 Testing the App

### Default Login Credentials:
- **Admin:** username=`admin`, password=`admin123`
- **Security Guard:** username=`security`, password=`security123`

### Test Workflow:
1. Login as Security Guard
2. Create a guest entry with photo
3. Login as Admin to see all entries
4. Test approval/rejection workflow

## 🔧 Troubleshooting

### Common Issues:
1. **Missing Android SDK:** Install Android Studio
2. **Build Errors:** Check Java version (need JDK 11+)
3. **Permission Issues:** Enable camera and storage permissions

### Support:
- Check README.md for detailed documentation
- All source code is included for customization
- SQLite database works completely offline

## 🎯 Quick Start Recommendation:

**For immediate testing:** Use GitHub Actions or online build service
**For development:** Install Android Studio
**For production:** Get release APK from build service

---
**Note:** This app works 100% offline once installed. No internet required for operation!
