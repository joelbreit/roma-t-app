# Architecture Patterns

This document describes key architectural patterns and implementation approaches used in Roma-T.

---

## Pattern 1: Video Upload Flow

### Components
1. **React Native App** - User initiates upload
2. **Amplify Storage** - Handles S3 upload with progress
3. **AppSync GraphQL** - Creates Video record
4. **S3 Event** - Triggers Lambda on upload complete
5. **Lambda** - Initiates processing

### Sequence
```
User → Select Video
  ↓
App → Upload to S3 (with progress tracking)
  ↓
App → Create Video record via GraphQL mutation
  ↓
S3 → Emit ObjectCreated event
  ↓
Lambda → Triggered by S3 event
  ↓
Lambda → Update Video status to PROCESSING
  ↓
Lambda → Create AnalysisResult record
  ↓
Lambda → Start processing (or trigger Step Functions)
```

### Implementation Notes
- Upload happens BEFORE GraphQL mutation (get S3 key first)
- Video record created only after successful upload
- Lambda receives S3 event with bucket/key
- Lambda queries DynamoDB to get Video record and userSelectedDate

---

## Pattern 2: Real-Time Progress Updates

### Components
1. **Lambda** - Updates progress during processing
2. **AppSync** - Automatically sends subscription notifications
3. **React Native App** - Subscribes to updates

### Implementation
```javascript
// In Lambda - Update progress
await appSyncClient.mutate({
  mutation: UPDATE_ANALYSIS_RESULT,
  variables: {
    input: {
      id: analysisResultId,
      progress: 50,
    }
  }
});

// In React Native - Subscribe
const subscription = API.graphql(
  graphqlOperation(onUpdateAnalysisResult, { id: analysisResultId })
).subscribe({
  next: ({ value }) => {
    setProgress(value.data.onUpdateAnalysisResult.progress);
  }
});
```

### Key Advantages
- No polling needed
- AppSync handles WebSocket connections
- Automatic reconnection on network issues
- Works even if app is backgrounded (mobile OS permitting)

---

## Pattern 3: Presigned URLs for Media Access

### Why Presigned URLs?
- S3 bucket is private (not public)
- Users need temporary access to their media
- Presigned URLs expire (default: 1 hour)

### Implementation
```javascript
// In React Native
import { Storage } from 'aws-amplify';

// Get presigned URL
const url = await Storage.get(s3Key, { 
  level: 'private',
  expires: 3600 // 1 hour
});

// Use in Image component
<Image source={{ uri: url }} />
```

### Flow
```
App → Request presigned URL from Amplify
  ↓
Amplify → Generate signed URL with temporary credentials
  ↓
App → Use URL to fetch image/video directly from S3
  ↓
URL expires after 1 hour
```

### Notes
- URLs are generated on-demand
- Each asset needs separate URL request
- Consider caching URLs in app for performance
- For frequently accessed assets, consider CloudFront (Stage 8)

---

## Pattern 4: Lambda Processing Architecture

### Stub Processing (Stages 1-4)
```javascript
exports.handler = async (event) => {
  const s3Key = event.Records[0].s3.object.key;
  
  // Find Video record by s3Key
  const video = await getVideoByS3Key(s3Key);
  
  // Simulate processing
  await updateProgress(video.id, 0);
  await sleep(3000);
  await updateProgress(video.id, 33);
  await sleep(3000);
  await updateProgress(video.id, 66);
  await sleep(3000);
  
  // Write dummy results
  const dummyResults = {
    summary: "Dummy analysis complete",
    dateRelevantFindings: `Analysis for ${video.userSelectedDate}`,
    metrics: { duration: 120 }
  };
  
  await updateAnalysisResult(video.id, {
    progress: 100,
    results: dummyResults,
    completedAt: new Date().toISOString()
  });
  
  await updateVideoStatus(video.id, 'COMPLETED');
};
```

### Real Processing (Stage 5+)
```javascript
exports.handler = async (event) => {
  const s3Key = event.Records[0].s3.object.key;
  const video = await getVideoByS3Key(s3Key);
  
  try {
    // Step 1: Validate video
    await updateProgress(video.id, 10);
    await validateVideo(s3Key);
    
    // Step 2: Extract metadata
    await updateProgress(video.id, 25);
    const metadata = await extractMetadata(s3Key);
    
    // Step 3: Run analysis
    await updateProgress(video.id, 50);
    const analysisData = await runAnalysis(
      s3Key, 
      video.userSelectedDate
    );
    
    // Step 4: Generate images
    await updateProgress(video.id, 75);
    const images = await generateImages(s3Key, analysisData);
    
    // Step 5: Store results
    await updateProgress(video.id, 90);
    const generatedAssets = images.map(img => ({
      type: 'IMAGE',
      s3Key: img.key,
      description: img.description
    }));
    
    await updateAnalysisResult(video.id, {
      progress: 100,
      results: analysisData,
      generatedAssets,
      completedAt: new Date().toISOString()
    });
    
    await updateVideoStatus(video.id, 'COMPLETED');
    
  } catch (error) {
    await updateVideoStatus(video.id, 'FAILED');
    throw error;
  }
};
```

---

## Pattern 5: GraphQL Mutations from Lambda

### Setup
Lambda needs AppSync endpoint and API key (or IAM auth).

```javascript
// In Lambda
const AWS = require('aws-sdk');
const https = require('https');
const urlParse = require('url').parse;
const appsyncUrl = process.env.APPSYNC_URL;
const region = process.env.AWS_REGION;

const makeRequest = async (query, variables) => {
  const req = new AWS.HttpRequest(appsyncUrl, region);
  req.method = 'POST';
  req.headers.host = urlParse(appsyncUrl).host;
  req.headers['Content-Type'] = 'application/json';
  req.body = JSON.stringify({ query, variables });
  
  // Sign request with IAM
  const signer = new AWS.Signers.V4(req, 'appsync', true);
  signer.addAuthorization(AWS.config.credentials, new Date());
  
  return new Promise((resolve, reject) => {
    const httpRequest = https.request({ ...req, host: urlParse(appsyncUrl).host }, (result) => {
      let data = '';
      result.on('data', chunk => data += chunk);
      result.on('end', () => resolve(JSON.parse(data)));
    });
    httpRequest.write(req.body);
    httpRequest.end();
  });
};
```

### Alternative: Use Amplify SDK in Lambda
```javascript
const Amplify = require('aws-amplify');
const { API } = Amplify;

// Configure Amplify in Lambda
Amplify.configure({
  API: {
    GraphQL: {
      endpoint: process.env.APPSYNC_URL,
      region: process.env.AWS_REGION,
      defaultAuthMode: 'iam'
    }
  }
});

// Make mutation
await API.graphql({
  query: updateAnalysisResult,
  variables: { input: { id, progress: 50 } }
});
```

---

## Pattern 6: Error Handling

### Lambda Error Handling
```javascript
exports.handler = async (event) => {
  const s3Key = event.Records[0].s3.object.key;
  let videoId;
  
  try {
    const video = await getVideoByS3Key(s3Key);
    videoId = video.id;
    
    await updateVideoStatus(videoId, 'PROCESSING');
    
    // Processing logic here
    await processVideo(video);
    
    await updateVideoStatus(videoId, 'COMPLETED');
    
  } catch (error) {
    console.error('Processing failed:', error);
    
    if (videoId) {
      await updateVideoStatus(videoId, 'FAILED');
      await updateAnalysisResult(videoId, {
        results: {
          error: error.message,
          errorDetails: error.stack
        }
      });
    }
    
    // Don't throw - we handled the error
    // Throwing would cause Lambda to retry
  }
};
```

### App-Side Error Handling
```javascript
// In React Native
const uploadVideo = async (videoUri, selectedDate) => {
  try {
    setUploading(true);
    setError(null);
    
    // Upload to S3
    const s3Key = await Storage.put(
      `videos/${Date.now()}.mp4`,
      { uri: videoUri },
      {
        level: 'private',
        contentType: 'video/mp4',
        progressCallback: (progress) => {
          setUploadProgress(progress.loaded / progress.total * 100);
        }
      }
    );
    
    // Create Video record
    const result = await API.graphql({
      query: createVideo,
      variables: {
        input: {
          filename: 'video.mp4',
          status: 'UPLOADED',
          uploadedAt: new Date().toISOString(),
          userSelectedDate: selectedDate,
          s3Key: s3Key.key
        }
      }
    });
    
    return result.data.createVideo;
    
  } catch (error) {
    console.error('Upload failed:', error);
    setError('Failed to upload video. Please try again.');
    throw error;
  } finally {
    setUploading(false);
  }
};
```

---

## Pattern 7: Environment Configuration

### Amplify Environments
```bash
# Create new environment
amplify env add staging

# Switch environments
amplify env checkout dev
amplify env checkout staging
amplify env checkout prod

# Each environment has separate:
# - S3 buckets
# - DynamoDB tables
# - Lambda functions
# - Cognito user pools
```

### Environment Variables in Lambda
```javascript
// Set via Amplify CLI
{
  "STAGE": "dev",
  "USE_DUMMY_PROCESSING": "true",
  "APPSYNC_URL": "https://...",
  "AWS_REGION": "us-east-1"
}

// Use in code
const isDev = process.env.STAGE === 'dev';
const useDummyProcessing = process.env.USE_DUMMY_PROCESSING === 'true';

if (isDev && useDummyProcessing) {
  await simulateProcessing();
} else {
  await realProcessing();
}
```

### App Configuration
```javascript
// aws-exports.js (auto-generated by Amplify)
const awsmobile = {
  aws_project_region: 'us-east-1',
  aws_cognito_region: 'us-east-1',
  aws_user_pools_id: 'us-east-1_xxxxx',
  aws_user_pools_web_client_id: 'xxxxx',
  aws_appsync_graphqlEndpoint: 'https://xxxxx',
  aws_appsync_region: 'us-east-1',
  aws_appsync_authenticationType: 'AMAZON_COGNITO_USER_POOLS',
  aws_user_files_s3_bucket: 'roma-t-storage-xxxxx',
  aws_user_files_s3_bucket_region: 'us-east-1',
};

// Import in App.js
import config from './aws-exports';
Amplify.configure(config);
```

---

## Pattern 8: Testing Strategies

### Unit Tests (Lambda)
```javascript
// Mock AppSync calls
jest.mock('./appsync-client');
const { updateAnalysisResult } = require('./appsync-client');

test('processes video successfully', async () => {
  const event = {
    Records: [{
      s3: {
        object: { key: 'uploads/user123/video456/original.mp4' }
      }
    }]
  };
  
  await handler(event);
  
  expect(updateAnalysisResult).toHaveBeenCalledWith(
    expect.any(String),
    expect.objectContaining({ progress: 100 })
  );
});
```

### Integration Tests (E2E)
```javascript
// In React Native app
test('upload and process video', async () => {
  // 1. Login
  await Auth.signIn('test@example.com', 'password');
  
  // 2. Upload video
  const video = await uploadVideo(testVideoUri, new Date());
  
  // 3. Wait for processing
  await waitFor(() => {
    expect(video.status).toBe('COMPLETED');
  }, { timeout: 70000 }); // 70 seconds
  
  // 4. Verify results
  expect(video.analysisResult).toBeDefined();
  expect(video.analysisResult.progress).toBe(100);
});
```

### Manual Testing Checklist
- [ ] Upload small video (< 10MB)
- [ ] Upload large video (> 50MB)
- [ ] Test with different date selections
- [ ] Kill and restart app during processing
- [ ] Test offline behavior
- [ ] Test with slow network
- [ ] Multiple simultaneous uploads
- [ ] Delete video during processing

---

## Common Gotchas

1. **S3 Event Lambda Trigger**: Make sure Lambda has permission to be invoked by S3
2. **GraphQL Auth**: Lambda needs IAM role with AppSync permissions
3. **Subscription Filters**: Subscribe to specific record IDs to avoid receiving all updates
4. **Cold Starts**: First Lambda invocation may be slow (5-10 seconds)
5. **GraphQL Query Limits**: AppSync has limits on query depth and complexity
6. **S3 Upload Size**: Default limit is 5GB per file in browser, but mobile is different
7. **Presigned URL Expiration**: Cache URLs but refresh if expired
8. **DynamoDB Capacity**: Use on-demand pricing or provision capacity appropriately
