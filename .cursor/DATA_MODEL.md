# Data Model Reference

## Overview
This document defines the complete data model for the Roma-T app. The model evolves across development stages.

---

## GraphQL Schema Evolution

### Stage 2: Initial Schema (No Auth)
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

### Stage 3: Add Date Parameter
```graphql
type Video @model {
  id: ID!
  filename: String!
  status: String!
  uploadedAt: AWSDateTime!
  userSelectedDate: AWSDate!  # NEW
  s3Key: String!
}
```

### Stage 4: Add Authentication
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

### Stage 6+: Complete Schema (With Media Assets)
```graphql
type Video @model @auth(rules: [{ allow: owner }]) {
  id: ID!
  filename: String!
  status: VideoStatus!
  uploadedAt: AWSDateTime!
  userSelectedDate: AWSDate!
  s3Key: String!
  analysisResult: AnalysisResult @hasOne
}

type AnalysisResult @model @auth(rules: [{ allow: owner }]) {
  id: ID!
  videoId: ID!
  video: Video @belongsTo
  progress: Int!
  processingStartedAt: AWSDateTime
  completedAt: AWSDateTime
  results: AWSJSON
  generatedAssets: [GeneratedAsset]
}

type GeneratedAsset {
  type: AssetType!
  s3Key: String!
  description: String
  thumbnailKey: String
  metadata: AWSJSON
}

enum VideoStatus {
  UPLOADED
  PROCESSING
  COMPLETED
  FAILED
}

enum AssetType {
  IMAGE
  VIDEO
}
```

---

## Field Descriptions

### Video Type

| Field | Type | Description |
|-------|------|-------------|
| `id` | ID! | Auto-generated unique identifier |
| `filename` | String! | Original filename from upload |
| `status` | VideoStatus! | Current processing status |
| `uploadedAt` | AWSDateTime! | Timestamp of upload completion |
| `userSelectedDate` | AWSDate! | Date parameter selected by user (important for analysis) |
| `s3Key` | String! | S3 object key for original video |
| `analysisResult` | AnalysisResult | Related analysis result (relationship) |

#### VideoStatus Values
- `UPLOADED`: Video uploaded successfully, not yet processing
- `PROCESSING`: Currently being analyzed
- `COMPLETED`: Analysis finished successfully
- `FAILED`: Processing encountered an error

### AnalysisResult Type

| Field | Type | Description |
|-------|------|-------------|
| `id` | ID! | Auto-generated unique identifier |
| `videoId` | ID! | Foreign key to parent Video |
| `video` | Video | Related video (relationship) |
| `progress` | Int! | Processing progress 0-100 |
| `processingStartedAt` | AWSDateTime | When processing began |
| `completedAt` | AWSDateTime | When processing finished (null if in progress) |
| `results` | AWSJSON | Analysis data (structure defined below) |
| `generatedAssets` | [GeneratedAsset] | Array of generated media files |

#### Results JSON Structure
```json
{
  "summary": "Human-readable analysis summary",
  "dateRelevantFindings": "Insights related to user's selected date",
  "metrics": {
    "duration": 120,
    "frameCount": 3600,
    "resolution": "1920x1080"
  },
  "analysisData": {
    // Custom analysis results
  }
}
```

### GeneratedAsset Type

| Field | Type | Description |
|-------|------|-------------|
| `type` | AssetType! | IMAGE or VIDEO |
| `s3Key` | String! | S3 object key for the asset |
| `description` | String | Human-readable description |
| `thumbnailKey` | String | S3 key for thumbnail (optional, mainly for videos) |
| `metadata` | AWSJSON | Additional asset-specific data |

#### Asset Metadata Examples
```json
// For IMAGE
{
  "width": 1920,
  "height": 1080,
  "format": "jpg",
  "generatedAt": "2025-10-29T12:00:00Z"
}

// For VIDEO
{
  "duration": 15,
  "width": 1920,
  "height": 1080,
  "format": "mp4",
  "codec": "h264",
  "generatedAt": "2025-10-29T12:00:00Z"
}
```

---

## S3 Storage Structure

```
uploads/
  {userId}/                          # Cognito user ID
    {videoId}/                       # Video record ID
      original.mp4                   # Original uploaded video
      processing-config.json         # Processing parameters
      outputs/
        result-image-1.jpg           # Generated image
        result-image-2.jpg           # Generated image
        result-video.mp4             # Generated video
        result-video-thumb.jpg       # Video thumbnail
        analysis-data.json           # Raw analysis data
```

### processing-config.json Structure
```json
{
  "videoId": "abc123",
  "userId": "user-xyz",
  "userSelectedDate": "2024-06-15",
  "uploadedAt": "2025-10-29T12:00:00Z",
  "filename": "original-name.mp4",
  "videoMetadata": {
    "duration": 120,
    "size": 52428800,
    "mimeType": "video/mp4"
  }
}
```

---

## Relationships

### Video → AnalysisResult (One-to-One)
- One Video has exactly one AnalysisResult
- AnalysisResult belongs to one Video
- Use `@hasOne` and `@belongsTo` directives

### AnalysisResult → GeneratedAsset (One-to-Many)
- One AnalysisResult has multiple GeneratedAssets
- GeneratedAsset is embedded (not a separate model)
- Stored as array in AnalysisResult

---

## Authorization Rules

All models use owner-based authorization:
```graphql
@auth(rules: [{ allow: owner }])
```

This means:
- Users can only CRUD their own records
- Amplify automatically adds `owner` field (Cognito user ID)
- AppSync enforces rules at GraphQL layer

---

## Query Examples

### Get User's Videos
```graphql
query ListMyVideos {
  listVideos(filter: { status: { eq: COMPLETED } }) {
    items {
      id
      filename
      uploadedAt
      userSelectedDate
      status
      analysisResult {
        progress
        completedAt
        generatedAssets {
          type
          s3Key
          description
        }
      }
    }
  }
}
```

### Subscribe to Processing Progress
```graphql
subscription OnAnalysisResultUpdate($id: ID!) {
  onUpdateAnalysisResult(filter: { id: { eq: $id } }) {
    id
    progress
    completedAt
  }
}
```

### Create Video Record
```graphql
mutation CreateVideo($input: CreateVideoInput!) {
  createVideo(input: $input) {
    id
    filename
    status
    uploadedAt
    userSelectedDate
    s3Key
  }
}
```

---

## DynamoDB Considerations

AppSync automatically creates DynamoDB tables with:
- Primary key: `id` (partition key)
- Global Secondary Index for `owner` (for auth queries)
- GSI for relationships if using `@hasOne`/`@belongsTo`

**You don't manually create tables** - Amplify handles this during `amplify push`.

---

## Evolution Strategy

1. **Start minimal** (Stage 2): Just Video and AnalysisResult with basic fields
2. **Add fields incrementally**: Each stage adds new fields without breaking existing
3. **Use AWSJSON for flexibility**: The `results` field allows arbitrary structure
4. **Schema migrations**: Amplify handles adding new fields to existing tables

**Important**: DynamoDB is schemaless, so adding new fields doesn't require migration. Existing records simply won't have the new field (appears as null in GraphQL).
