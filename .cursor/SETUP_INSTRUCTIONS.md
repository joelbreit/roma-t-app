# Roma-T Project Setup Instructions

## Quick Setup

### 1. Create Project Directory and Initialize React Native App

```bash
npx create-expo-app roma-t
cd roma-t
```

This single command creates a new Expo/React Native project called "roma-t" with all necessary dependencies and configuration.

### 2. Add Documentation to Your Project

Copy the `.cursor` folder from the documentation package into your `roma-t` project root:

```
roma-t/
├── .cursor/              ← Place the documentation folder here
│   ├── README.md
│   ├── PROJECT_OVERVIEW.md
│   ├── ARCHITECTURE_PATTERNS.md
│   ├── DATA_MODEL.md
│   ├── DEVELOPMENT_STAGES.md
│   ├── STAGE_1_GUIDE.md
│   └── QUICK_REFERENCE.md
├── App.js
├── package.json
└── ... (other Expo-generated files)
```

### 3. Install AWS Amplify

Amplify Gen 1 Only

```bash
npm install aws-amplify @aws-amplify/react-native @react-native-community/netinfo @react-native-async-storage/async-storage
```

### 4. Install Required Expo Packages

```bash
npx expo install expo-document-picker expo-file-system
```

### 5. Initialize Amplify Backend

```bash
amplify init
```

**Configuration answers:**
- Project name: `romatBackend`
- Environment: `dev`
- Default editor: (your choice)
- App type: `javascript`
- Framework: `react-native`
- Source directory: `src`
- Distribution directory: `build`
- Build command: `npm run build`
- Start command: `npm start`
- Use AWS profile: `yes` (select your profile)

**Note:** If you don't have AWS CLI configured, run `aws configure` first, then `amplify configure` to set up Amplify CLI.

---

## That's It!

You now have:
- ✅ React Native/Expo project initialized
- ✅ AWS Amplify installed and configured
- ✅ Complete documentation in `.cursor/` folder
- ✅ Ready to start Stage 1 implementation

---

## Next Steps

1. **Read the documentation:**
   - Start with `.cursor/README.md` for overview
   - Then read `.cursor/STAGE_1_GUIDE.md` for implementation steps

2. **Begin Stage 1 implementation:**
   - Add S3 storage: `amplify add storage`
   - Create Lambda function for processing
   - Build upload UI in React Native
   - Test end-to-end flow

3. **Use Cursor AI effectively:**
   - Reference the `.cursor/` docs in your prompts
   - Example: "Following STAGE_1_GUIDE.md, implement the VideoUploader component"
   - The docs provide context so AI agents can help you build correctly

---

## Project Structure After Setup

```
roma-t/
├── .cursor/                 # Documentation (guides for you and AI)
├── .expo/                   # Expo config (auto-generated)
├── amplify/                 # Amplify backend (auto-generated after amplify init)
├── assets/                  # Images, fonts, etc.
├── src/                     # Your app source code (create this)
│   ├── screens/
│   ├── components/
│   └── utils/
├── .gitignore
├── App.js                   # Main app entry point
├── app.json                 # Expo configuration
├── aws-exports.js          # Amplify config (auto-generated, don't commit)
├── babel.config.js
├── package.json
└── README.md
```

---

## Prerequisites Checklist

Before starting, ensure you have:

- [ ] **Node.js 18+** installed (`node --version`)
- [ ] **npm** installed (`npm --version`)
- [ ] **AWS Account** with access keys
- [ ] **AWS CLI** configured (`aws configure`)
- [ ] **Amplify CLI** installed (`npm install -g @aws-amplify/cli`)
- [ ] **Expo CLI** installed (`npm install -g expo-cli`) or use npx
- [ ] **iOS Simulator** (Mac) or **Android Emulator** set up

---

## Useful Commands Reference

### Start Development Server
```bash
npm start
# or
npx expo start
```

### Run on iOS/Android
```bash
npx expo run:ios
npx expo run:android
```

### Amplify Commands
```bash
amplify status          # Check backend status
amplify push            # Deploy backend changes
amplify console         # Open AWS console
```

### Get Help
```bash
expo --help
amplify --help
```

---

## Troubleshooting Setup

### "Amplify command not found"
```bash
npm install -g @aws-amplify/cli
```

### "AWS credentials not configured"
```bash
aws configure
# Then enter your access key, secret key, and region
```

### "Expo command not found"
```bash
npm install -g expo-cli
# Or use npx: npx expo start
```

### "Can't find module"
```bash
rm -rf node_modules package-lock.json
npm install
```

---

## Git Setup (Optional but Recommended)

```bash
cd roma-t
git init
git add .
git commit -m "Initial commit"

# Add to .gitignore (if not already there):
echo "aws-exports.js" >> .gitignore
echo "amplify/\#current-cloud-backend" >> .gitignore
```

**Important:** Never commit `aws-exports.js` or Amplify environment-specific files.

---

## Ready to Start!

You're all set! Open `.cursor/STAGE_1_GUIDE.md` and begin building your video analysis app.

**Remember:** The `.cursor/` documentation is designed to be referenced by both you and Cursor AI agents. Include relevant doc names in your prompts for best results.

Example prompt for Cursor:
> "Following STAGE_1_GUIDE.md, help me implement the Lambda function for processing videos with dummy data"

Good luck! 🚀
