# Roma-T: Video Analysis Mobile App

## Project Purpose
A mobile app that allows users to upload videos for analysis. The analysis process takes approximately 1 minute and generates images and/or videos based on the original video. Results are saved per user account.

## Key Features
- User authentication (login/signup)
- Video file upload with progress tracking
- User-selected date parameter (important for analysis)
- Real-time processing progress updates
- Analysis results with generated media (images and videos)
- Per-user result history

## Tech Stack

### Frontend
- **React Native with Expo** (managed workflow)
- Expo simplifies native builds and provides OTA updates
- AWS Amplify libraries for backend integration

### Backend (AWS)
- **Amplify Auth**: Cognito for user management
- **Amplify Storage**: S3 for video and media storage
- **Amplify API**: AppSync GraphQL API with real-time subscriptions
- **Lambda**: Processing orchestration
- **DynamoDB**: Data persistence (auto-managed by AppSync)
- **Step Functions** (later stages): Workflow orchestration
- **MediaConvert** (later stages): Video generation

## Core Workflow
1. User logs in
2. User selects a date and video file
3. Video uploads to S3 with progress tracking
4. Backend processes video (~1 minute)
5. Real-time progress updates via GraphQL subscriptions
6. Generated images/videos stored in S3
7. Results displayed in app with media gallery

## S3 Storage Structure
```
uploads/
  {userId}/
    {videoId}/
      original.mp4
      processing-config.json
      outputs/
        result-image-1.jpg
        result-image-2.jpg
        result-video.mp4
        analysis-data.json
```

## Data Model Overview

### Video
- Represents an uploaded video
- Tracks status: UPLOADED, PROCESSING, COMPLETED, FAILED
- Links to user and analysis results
- Stores user-selected date parameter

### AnalysisResult
- Stores processing progress (0-100)
- Contains analysis data (JSON)
- Lists generated assets (images/videos)
- Linked to parent Video

### GeneratedAsset
- References S3 keys for generated media
- Type: IMAGE or VIDEO
- Includes description and metadata

## Architecture Principles
- Real-time updates via GraphQL subscriptions (not polling)
- User-specific data isolation with Amplify auth rules
- Presigned URLs for secure media access
- Incremental development with testable stages
