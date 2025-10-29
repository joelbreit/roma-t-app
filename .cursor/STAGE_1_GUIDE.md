# Stage 1 Implementation Guide

**Status:** CURRENT STAGE
**Goal:** Get end-to-end flow working with fake data - no auth, no database, no real processing

---

## Prerequisites

### Required Tools
- Node.js 18+ and npm
- AWS CLI configured with credentials
- Amplify CLI: `npm install -g @aws-amplify/cli`
- Expo CLI: `npm install -g expo-cli` (or use npx)
- iOS Simulator (Mac) or Android Emulator

### AWS Setup
```bash
# Configure AWS CLI if not already done
aws configure

# Initialize Amplify CLI (one-time setup)
amplify configure
```

---

## Step-by-Step Implementation

### 1. Initialize Amplify Backend

```bash
cd roma-t
amplify init
```

**Answers:**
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

### 2. Add S3 Storage

```bash
amplify add storage
```

**Answers:**
- Select service: `Content (Images, audio, video, etc.)`
- Provide a friendly name: `romatStorage`
- Provide bucket name: `romatvideos` (or leave default)
- Who should have access: `Auth and guest users` (we'll restrict later)
- What kind of access for Auth users: `create/update, read, delete`
- What kind of access for Guest users: `create/update, read` (Stage 1 only)
- Add Lambda trigger: `Yes`

When prompted to create Lambda:
- Provide a friendly name: `S3TriggerProcessor`
- Provide Lambda function name: `processVideo`
- Choose template: `Hello World`
- Configure advanced settings: `No`

### 3. Deploy Backend

```bash
amplify push
```

This creates:
- S3 bucket for video storage
- Lambda function triggered on upload
- IAM roles and permissions

---

## Frontend (React Native) Implementation

### 1. Install Dependencies

```bash
cd roma-t
npm install aws-amplify @aws-amplify/react-native @react-native-community/netinfo @react-native-async-storage/async-storage
npm install expo-document-picker expo-file-system
```

### 2. Project Structure

```
roma-t/
├── App.js                 # Main app entry
├── src/
│   ├── screens/
│   │   ├── UploadScreen.js
│   │   └── ResultsScreen.js
│   ├── components/
│   │   ├── VideoUploader.js
│   │   └── ProgressBar.js
│   └── utils/
│       └── storage.js
├── amplify/              # Amplify backend (auto-generated)
└── aws-exports.js        # Amplify config (auto-generated)
```

### 3. Key Components to Build

#### App.js
- Configure Amplify
- Set up navigation (if using React Navigation)
- Render UploadScreen

#### UploadScreen.js
- Video picker button
- Upload progress bar
- Display upload status
- Poll for results after upload

#### VideoUploader Component
```javascript
// Key functionality:
1. Pick video file using expo-document-picker
2. Upload to S3 using Storage.put()
3. Track upload progress
4. After upload completes, poll S3 for results file
5. Display results when found
```

### 4. Amplify Configuration

In `App.js`:
```javascript
import Amplify from 'aws-amplify';
import config from './aws-exports';

Amplify.configure({
  ...config,
  Storage: {
    AWSS3: {
      bucket: config.aws_user_files_s3_bucket,
      region: config.aws_user_files_s3_bucket_region,
    }
  }
});
```

---

## Lambda Function Implementation

### File: `amplify/backend/function/processVideo/src/index.js`

```javascript
const AWS = require('aws-sdk');
const s3 = new AWS.S3();

exports.handler = async (event) => {
  console.log('Received S3 event:', JSON.stringify(event, null, 2));
  
  // Get the S3 object details
  const bucket = event.Records[0].s3.bucket.name;
  const key = decodeURIComponent(event.Records[0].s3.object.key.replace(/\+/g, ' '));
  
  console.log(`Processing video: ${bucket}/${key}`);
  
  try {
    // Simulate processing time (10 seconds)
    console.log('Starting processing simulation...');
    await sleep(10000);
    
    // Create dummy results
    const dummyResults = {
      videoKey: key,
      processedAt: new Date().toISOString(),
      status: 'completed',
      summary: 'This is a dummy analysis result',
      metrics: {
        duration: 120,
        frameCount: 3600,
        resolution: '1920x1080'
      },
      findings: [
        'Dummy finding 1',
        'Dummy finding 2',
        'Dummy finding 3'
      ]
    };
    
    // Write results to S3 (same directory as video)
    const resultsKey = key.replace(/\.[^/.]+$/, '') + '-results.json';
    
    await s3.putObject({
      Bucket: bucket,
      Key: resultsKey,
      Body: JSON.stringify(dummyResults, null, 2),
      ContentType: 'application/json'
    }).promise();
    
    console.log(`Results written to: ${resultsKey}`);
    
    return {
      statusCode: 200,
      body: JSON.stringify({ message: 'Processing complete', resultsKey })
    };
    
  } catch (error) {
    console.error('Error processing video:', error);
    throw error;
  }
};

function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}
```

### Deploy Lambda Changes

After editing the Lambda:
```bash
amplify push function
```

Or to push all changes:
```bash
amplify push
```

---

## Testing Checklist

### Manual Tests

1. **Basic Upload**
   - [ ] Select video file (use small test video ~5-10MB)
   - [ ] See upload progress bar
   - [ ] Upload completes successfully
   - [ ] Check S3 console - video file exists

2. **Lambda Trigger**
   - [ ] Wait 10 seconds after upload
   - [ ] Check CloudWatch Logs for Lambda execution
   - [ ] Check S3 console - results JSON file exists

3. **Results Display**
   - [ ] App polls and finds results file
   - [ ] Results display in app (even if just JSON text)

4. **Different Video Sizes**
   - [ ] Upload 5MB video
   - [ ] Upload 20MB video
   - [ ] Upload 50MB video (test larger files)

5. **Error Cases**
   - [ ] Cancel upload mid-way (should handle gracefully)
   - [ ] Upload invalid file type (should reject or handle)
   - [ ] Test with poor network (slow upload)

---

## Common Issues & Solutions

### Issue: Lambda not triggering
**Solution:** Check Lambda permissions and S3 event notification
```bash
# Verify Lambda has S3 invoke permission
aws lambda get-policy --function-name processVideo-dev

# Check S3 bucket notifications
aws s3api get-bucket-notification-configuration --bucket YOUR_BUCKET_NAME
```

### Issue: Can't upload to S3
**Solution:** Check Amplify configuration and guest access
```bash
# Verify storage is configured
amplify status

# Check IAM policy for guest access
```

### Issue: Results file not found
**Solution:** 
- Check Lambda CloudWatch logs for errors
- Verify Lambda is writing to correct S3 location
- Add logging to see resultsKey path

### Issue: Upload progress not showing
**Solution:** Ensure progressCallback is properly connected:
```javascript
Storage.put(key, file, {
  progressCallback: (progress) => {
    console.log(`Uploaded: ${progress.loaded}/${progress.total}`);
    setProgress(progress.loaded / progress.total * 100);
  }
})
```

---

## Verification Steps

Before moving to Stage 2:

- [ ] Video uploads successfully from mobile device/simulator
- [ ] Upload progress bar works and is accurate
- [ ] Lambda triggers automatically on upload
- [ ] Lambda logs show in CloudWatch
- [ ] Results JSON file appears in S3 after ~10 seconds
- [ ] App finds and displays results
- [ ] Can upload multiple videos sequentially
- [ ] Files are organized in S3 bucket

---

## S3 Structure (Stage 1)

```
bucket-name/
  public/
    video-1698765432.mp4
    video-1698765432-results.json
    video-1698765555.mp4
    video-1698765555-results.json
```

Note: Everything is in `public/` for now since we don't have auth. Stage 4 will reorganize to `private/{userId}/`

---

## Next Steps

Once Stage 1 is working:
1. Verify all checklist items above
2. Take screenshots/notes of working flow
3. Commit to git (don't commit aws-exports.js - add to .gitignore)
4. Move to Stage 2: Add GraphQL API and real-time subscriptions

---

## Key Learnings from Stage 1

By completing Stage 1, you'll have:
- ✅ Working Amplify project
- ✅ S3 upload with progress tracking
- ✅ Lambda triggered by S3 events
- ✅ End-to-end video upload → processing → results flow
- ✅ Foundation for adding database and auth

**This validates the hardest parts of the architecture early!**
