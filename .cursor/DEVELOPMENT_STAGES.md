# Development Stages

This project is designed to be built incrementally, with each stage adding functionality while remaining deployable and testable.

## Stage 1: Basic Upload & Stub Processing (Week 1-2)
**Status:** CURRENT
**Goal:** Get end-to-end flow working with fake data

### What to Build
- Initialize Amplify project (minimal config)
- Create React Native/Expo app with Amplify libraries
- Set up basic S3 storage
- Simple video picker UI
- Upload to S3 with progress bar
- Lambda that triggers on S3 upload and:
  - Waits 10 seconds (simulates processing)
  - Writes dummy JSON result to S3
  - Returns success
- App polls S3 for results file (basic, no subscriptions yet)
- Display dummy results (just JSON text is fine)

### What's NOT Included
- ❌ Authentication (public bucket for now)
- ❌ Database/GraphQL API
- ❌ Real processing
- ❌ Real-time subscriptions

### Success Criteria
- [ ] Can select and upload video from mobile device
- [ ] See upload progress bar
- [ ] Lambda triggers automatically on upload
- [ ] See dummy results after ~10 seconds
- [ ] Can verify files in S3 console

### Testing Strategy
- Manually test with videos of different sizes (10MB, 50MB, 100MB)
- Check Lambda logs in CloudWatch
- Verify S3 bucket contents

---

## Stage 2: Add Database & Real-time Updates (Week 3)
**Goal:** Replace polling with proper state management

### What to Add
- Run `amplify add api` → GraphQL
- Create minimal GraphQL schema (Video, AnalysisResult)
- DynamoDB tables auto-created
- On upload complete: Create Video record via GraphQL
- Lambda updates Video status and AnalysisResult progress
- Lambda simulates processing with progress updates (0%, 50%, 100%)
- App subscribes to AnalysisResult updates via GraphQL subscription
- Real-time progress bar

### GraphQL Schema (Minimal)
```graphql
type Video @model {
  id: ID!
  filename: String!
  status: String!
  uploadedAt: AWSDateTime!
  s3Key: String!
}

type AnalysisResult @model {
  id: ID!
  videoId: ID!
  progress: Int!
  results: AWSJSON
}
```

### What's Still NOT Included
- ❌ Authentication
- ❌ Real processing
- ❌ User-selected date

### Success Criteria
- [ ] Video records persist in DynamoDB
- [ ] Real-time progress updates work
- [ ] App restarts preserve data
- [ ] GraphQL subscriptions work reliably

---

## Stage 3: Add User-Selected Date Parameter (Week 4)
**Goal:** Capture and pass metadata through pipeline

### What to Add
- Date picker in upload UI
- Update GraphQL schema to include `userSelectedDate` on Video
- Store date with Video record
- Lambda reads date from Video record
- Include date in dummy results

### Updated Schema
```graphql
type Video @model {
  id: ID!
  filename: String!
  status: String!
  uploadedAt: AWSDateTime!
  userSelectedDate: AWSDate!
  s3Key: String!
}
```

### What's Still NOT Included
- ❌ Authentication
- ❌ Real processing

### Success Criteria
- [ ] Date picker works in UI
- [ ] Date is stored with Video record
- [ ] Lambda can access the date
- [ ] Dummy results reference the date

---

## Stage 4: Authentication (Week 5)
**Goal:** Add user accounts without breaking existing flow

### What to Add
- Run `amplify add auth` → Cognito
- Update GraphQL schema with auth rules
- Add Login/Signup screens
- Wrap app in authentication check
- Uploads now associated with logged-in user
- Users only see their own videos

### Updated Schema with Auth
```graphql
type Video @model @auth(rules: [{ allow: owner }]) {
  id: ID!
  filename: String!
  status: String!
  uploadedAt: AWSDateTime!
  userSelectedDate: AWSDate!
  s3Key: String!
}

type AnalysisResult @model @auth(rules: [{ allow: owner }]) {
  id: ID!
  videoId: ID!
  progress: Int!
  results: AWSJSON
}
```

### Migration
- Wipe test data or use Amplify migration tools
- All new uploads have `owner` field

### Success Criteria
- [ ] Users can sign up and log in
- [ ] Uploads are user-specific
- [ ] Users only see their own videos
- [ ] Existing upload flow still works

---

## Stage 5: Structured Storage & Real Processing (Week 6-7)
**Goal:** Implement actual video analysis

### What to Add
- Reorganize S3 structure to `uploads/{userId}/{videoId}/`
- Replace dummy processing Lambda with real logic
- Extract frames, run analysis using date parameter
- Actually takes ~1 minute
- Update progress based on actual steps
- Store structured results

### Processing Steps
1. Validate video
2. Extract metadata
3. Run analysis (use date parameter)
4. Generate analysis-data.json
5. Store in outputs/ folder

### Keep It Simple
- Start with basic analysis
- Generate one simple output
- Prove real processing works

### Success Criteria
- [ ] Real analysis completes in ~1 minute
- [ ] Progress updates reflect actual steps
- [ ] Date parameter is used in analysis
- [ ] Structured results are stored

---

## Stage 6: Image Generation (Week 8)
**Goal:** Add first type of media output

### What to Add
- Update GraphQL schema with GeneratedAsset type
- Processing generates 1-2 images
- Store in `outputs/` folder
- Return S3 keys in results
- App fetches presigned URLs
- Display images in results UI

### Updated Schema
```graphql
type GeneratedAsset {
  type: String!
  s3Key: String!
  description: String
}

type AnalysisResult @model @auth(rules: [{ allow: owner }]) {
  id: ID!
  videoId: ID!
  progress: Int!
  results: AWSJSON
  generatedAssets: [GeneratedAsset]
}
```

### Image Generation Options
- Thumbnail extraction
- Heatmap visualization
- Timeline graph
- Any analysis-specific imagery

### Success Criteria
- [ ] Images are generated during processing
- [ ] Images stored in S3 outputs folder
- [ ] Presigned URLs work
- [ ] Images display in app

---

## Stage 7: Video Generation (Week 9-10)
**Goal:** Add video outputs

### What to Add
- Choose video generation approach:
  - **Option A:** AWS MediaConvert (recommended for simplicity)
  - **Option B:** FFmpeg in ECS (more flexible)
- Generate processed video or highlight reel
- Update generatedAssets with video type
- Add video player in results UI
- Generate video thumbnail

### MediaConvert Flow
1. Lambda triggers MediaConvert job
2. Monitor job progress via EventBridge
3. Update AnalysisResult progress
4. Store output video in S3

### Success Criteria
- [ ] Videos are generated during processing
- [ ] Videos stored in S3 outputs folder
- [ ] Video player works in app
- [ ] Thumbnails generate automatically

---

## Stage 8: Polish & Production (Week 11+)
**Goal:** Production-ready features

### What to Add
- Step Functions for complex workflows (optional)
- Error handling & retry logic
- Push notifications when processing completes
- Better UI/UX polish
- CloudFront for asset delivery (optional)
- S3 lifecycle policies
- Monitoring/alerting (CloudWatch alarms)
- Multiple environments (dev/staging/prod)
- Delete video functionality
- Video history list view

### Success Criteria
- [ ] Error cases handled gracefully
- [ ] Users notified when processing completes
- [ ] Production environment configured
- [ ] Monitoring and alerts set up

---

## Development Principles

1. **Each stage is deployable** - Stop at any stage and have a working app
2. **No big bang rewrites** - Each stage adds to the previous
3. **Test hard parts early** - Upload and real-time updates tested in stages 1-2
4. **Defer expensive decisions** - Video generation approach decided later
5. **Auth adds easily** - Data model established before adding auth

## Environment Variable for Testing

Throughout development, keep a toggle for dummy processing:

```javascript
// In Lambda
const USE_DUMMY_PROCESSING = process.env.STAGE === 'dev';

if (USE_DUMMY_PROCESSING) {
  await simulateProcessing();
} else {
  await realProcessing();
}
```

This allows quick testing without waiting for real processing.
