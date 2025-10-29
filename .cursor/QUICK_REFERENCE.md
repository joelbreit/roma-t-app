# Quick Reference Cheat Sheet

Essential commands and code snippets for Roma-T development.

---

## Amplify CLI Commands

Amplify Gen 1 Only

### Project Management
```bash
# Initialize new Amplify project
amplify init

# Check current status
amplify status

# Push changes to cloud
amplify push

# Pull latest backend config
amplify pull

# Delete all resources
amplify delete
```

### Environment Management
```bash
# List environments
amplify env list

# Add new environment
amplify env add staging

# Switch environment
amplify env checkout dev

# Remove environment
amplify env remove staging
```

### Service Management
```bash
# Add authentication
amplify add auth

# Add GraphQL API
amplify add api

# Add S3 storage
amplify add storage

# Add Lambda function
amplify add function

# Update existing service
amplify update api

# Remove service
amplify remove storage
```

### Console Access
```bash
# Open Amplify console
amplify console

# Open specific service console
amplify console api
amplify console auth
amplify console storage
```

---

## React Native / Expo Commands

### Project Setup
```bash
# Create new Expo project
npx create-expo-app roma-t

# Install dependencies
npm install

# Start development server
npm start
# or
npx expo start

# Start with specific platform
npx expo start --ios
npx expo start --android
```

### Testing
```bash
# Run on iOS simulator
npx expo run:ios

# Run on Android emulator
npx expo run:android

# Clear cache
npx expo start -c
```

---

## AWS Amplify Code Snippets

### Upload Video to S3
```javascript
import { Storage } from 'aws-amplify';

const uploadVideo = async (fileUri) => {
  const response = await fetch(fileUri);
  const blob = await response.blob();
  
  const result = await Storage.put(
    `videos/${Date.now()}.mp4`,
    blob,
    {
      level: 'private', // or 'public' for Stage 1
      contentType: 'video/mp4',
      progressCallback: (progress) => {
        const percentage = (progress.loaded / progress.total) * 100;
        console.log(`Upload progress: ${percentage}%`);
      }
    }
  );
  
  return result.key;
};
```

### Get Presigned URL
```javascript
import { Storage } from 'aws-amplify';

const getVideoUrl = async (s3Key) => {
  const url = await Storage.get(s3Key, {
    level: 'private',
    expires: 3600 // 1 hour
  });
  return url;
};
```

### List Files
```javascript
import { Storage } from 'aws-amplify';

const listVideos = async () => {
  const result = await Storage.list('videos/', {
    level: 'private'
  });
  return result.results;
};
```

### Delete File
```javascript
import { Storage } from 'aws-amplify';

const deleteVideo = async (s3Key) => {
  await Storage.remove(s3Key, {
    level: 'private'
  });
};
```

---

## GraphQL Operations

### Create Video Record
```javascript
import { API, graphqlOperation } from 'aws-amplify';
import { createVideo } from './graphql/mutations';

const createVideoRecord = async (videoData) => {
  const result = await API.graphql(
    graphqlOperation(createVideo, {
      input: {
        filename: videoData.filename,
        status: 'UPLOADED',
        uploadedAt: new Date().toISOString(),
        userSelectedDate: videoData.date,
        s3Key: videoData.s3Key
      }
    })
  );
  return result.data.createVideo;
};
```

### Query Videos
```javascript
import { API, graphqlOperation } from 'aws-amplify';
import { listVideos } from './graphql/queries';

const getMyVideos = async () => {
  const result = await API.graphql(
    graphqlOperation(listVideos, {
      filter: {
        status: { eq: 'COMPLETED' }
      }
    })
  );
  return result.data.listVideos.items;
};
```

### Subscribe to Updates
```javascript
import { API, graphqlOperation } from 'aws-amplify';
import { onUpdateAnalysisResult } from './graphql/subscriptions';

const subscribeToProgress = (analysisResultId, callback) => {
  const subscription = API.graphql(
    graphqlOperation(onUpdateAnalysisResult, {
      filter: { id: { eq: analysisResultId } }
    })
  ).subscribe({
    next: ({ value }) => {
      callback(value.data.onUpdateAnalysisResult);
    },
    error: (error) => {
      console.error('Subscription error:', error);
    }
  });
  
  return subscription; // Call .unsubscribe() to stop
};

// Usage
const subscription = subscribeToProgress('result-123', (data) => {
  setProgress(data.progress);
});

// Later: cleanup
subscription.unsubscribe();
```

### Update Record
```javascript
import { API, graphqlOperation } from 'aws-amplify';
import { updateVideo } from './graphql/mutations';

const updateVideoStatus = async (videoId, status) => {
  await API.graphql(
    graphqlOperation(updateVideo, {
      input: {
        id: videoId,
        status: status
      }
    })
  );
};
```

---

## Authentication

### Sign Up
```javascript
import { Auth } from 'aws-amplify';

const signUp = async (email, password) => {
  try {
    const result = await Auth.signUp({
      username: email,
      password: password,
      attributes: {
        email: email
      }
    });
    return result.user;
  } catch (error) {
    console.error('Error signing up:', error);
    throw error;
  }
};
```

### Confirm Sign Up
```javascript
import { Auth } from 'aws-amplify';

const confirmSignUp = async (email, code) => {
  await Auth.confirmSignUp(email, code);
};
```

### Sign In
```javascript
import { Auth } from 'aws-amplify';

const signIn = async (email, password) => {
  const user = await Auth.signIn(email, password);
  return user;
};
```

### Get Current User
```javascript
import { Auth } from 'aws-amplify';

const getCurrentUser = async () => {
  try {
    const user = await Auth.currentAuthenticatedUser();
    return user;
  } catch (error) {
    return null; // Not authenticated
  }
};
```

### Sign Out
```javascript
import { Auth } from 'aws-amplify';

const signOut = async () => {
  await Auth.signOut();
};
```

---

## Lambda (Node.js)

### Basic Handler Structure
```javascript
exports.handler = async (event) => {
  console.log('Event:', JSON.stringify(event, null, 2));
  
  try {
    // Your logic here
    
    return {
      statusCode: 200,
      body: JSON.stringify({ message: 'Success' })
    };
  } catch (error) {
    console.error('Error:', error);
    return {
      statusCode: 500,
      body: JSON.stringify({ error: error.message })
    };
  }
};
```

### S3 Event Handler
```javascript
const AWS = require('aws-sdk');
const s3 = new AWS.S3();

exports.handler = async (event) => {
  const bucket = event.Records[0].s3.bucket.name;
  const key = decodeURIComponent(
    event.Records[0].s3.object.key.replace(/\+/g, ' ')
  );
  
  console.log(`Processing: s3://${bucket}/${key}`);
  
  // Get object
  const object = await s3.getObject({
    Bucket: bucket,
    Key: key
  }).promise();
  
  // Process...
  
  // Put result
  await s3.putObject({
    Bucket: bucket,
    Key: key + '-result.json',
    Body: JSON.stringify(result),
    ContentType: 'application/json'
  }).promise();
};
```

### GraphQL Mutation from Lambda
```javascript
const AWS = require('aws-sdk');
const https = require('https');
const urlParse = require('url').parse;

const makeGraphQLRequest = async (query, variables) => {
  const appsyncUrl = process.env.API_URL;
  const region = process.env.AWS_REGION;
  
  const req = new AWS.HttpRequest(appsyncUrl, region);
  req.method = 'POST';
  req.headers.host = urlParse(appsyncUrl).host;
  req.headers['Content-Type'] = 'application/json';
  req.body = JSON.stringify({ query, variables });
  
  const signer = new AWS.Signers.V4(req, 'appsync', true);
  signer.addAuthorization(AWS.config.credentials, new Date());
  
  return new Promise((resolve, reject) => {
    const httpRequest = https.request(
      { ...req, host: urlParse(appsyncUrl).host },
      (result) => {
        let data = '';
        result.on('data', chunk => data += chunk);
        result.on('end', () => resolve(JSON.parse(data)));
      }
    );
    httpRequest.on('error', reject);
    httpRequest.write(req.body);
    httpRequest.end();
  });
};

// Usage
const mutation = `
  mutation UpdateProgress($id: ID!, $progress: Int!) {
    updateAnalysisResult(input: {id: $id, progress: $progress}) {
      id
      progress
    }
  }
`;

await makeGraphQLRequest(mutation, {
  id: 'result-123',
  progress: 50
});
```

---

## Debugging

### View CloudWatch Logs
```bash
# Via AWS CLI
aws logs tail /aws/lambda/processVideo-dev --follow

# Or use Amplify console
amplify console function
# Select function, click "View logs"
```

### View AppSync Logs
```bash
# Enable logging first in AppSync console
# Then view in CloudWatch Logs group:
# /aws/appsync/apis/[API_ID]
```

### Test Lambda Locally
```bash
# Install SAM CLI
brew install aws-sam-cli

# Test function
sam local invoke processVideo -e event.json
```

### React Native Debugging
```javascript
// Console logs appear in terminal where you ran 'npm start'
console.log('Debug info:', data);

// Use React DevTools
npx react-devtools

// View network requests
// Enable Network Inspector in React Native Debugger
```

---

## Environment Variables

### Set in Lambda
```bash
# Via Amplify CLI - edit function
amplify update function

# Or manually edit:
# amplify/backend/function/[function-name]/[function-name]-cloudformation-template.json
```

### Access in Lambda
```javascript
const stage = process.env.STAGE;
const apiUrl = process.env.API_URL;
```

### Set in React Native
```javascript
// Use .env files with react-native-dotenv
// Or hardcode in aws-exports.js (auto-generated)

import config from './aws-exports';
const bucketName = config.aws_user_files_s3_bucket;
```

---

## Common Patterns

### Loading State
```javascript
const [loading, setLoading] = useState(false);
const [error, setError] = useState(null);

const fetchData = async () => {
  try {
    setLoading(true);
    setError(null);
    const data = await someAsyncOperation();
    return data;
  } catch (err) {
    setError(err.message);
  } finally {
    setLoading(false);
  }
};
```

### Progress Tracking
```javascript
const [progress, setProgress] = useState(0);

const uploadWithProgress = async (file) => {
  await Storage.put(key, file, {
    progressCallback: (p) => {
      setProgress((p.loaded / p.total) * 100);
    }
  });
};
```

### Subscription Cleanup
```javascript
useEffect(() => {
  const subscription = subscribeToUpdates(id, handleUpdate);
  
  return () => {
    subscription.unsubscribe();
  };
}, [id]);
```

---

## Troubleshooting

### "No Credentials" Error
```bash
# Reconfigure AWS
aws configure

# Or set environment variables
export AWS_ACCESS_KEY_ID=xxx
export AWS_SECRET_ACCESS_KEY=xxx
export AWS_REGION=us-east-1
```

### "AppSync Query Failed"
- Check auth rules in schema
- Verify user is authenticated
- Check IAM permissions for Lambda

### "S3 Upload Failed"
- Check storage permissions
- Verify bucket exists: `amplify status`
- Check CORS configuration

### "Lambda Not Triggering"
- Verify S3 event notification configured
- Check Lambda execution role permissions
- View CloudWatch logs for errors

### Changes Not Reflecting
```bash
# Push all changes
amplify push

# Or push specific category
amplify push function
amplify push api
```
