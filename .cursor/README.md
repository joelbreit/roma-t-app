# Roma-T Documentation

This folder contains comprehensive documentation for the Roma-T video analysis mobile app project, designed for use with Cursor AI agents.

## Document Overview

### 📋 [PROJECT_OVERVIEW.md](./PROJECT_OVERVIEW.md)
High-level project description, tech stack, and core concepts.
- **Use when:** Starting the project or need to understand the big picture
- **Contains:** Purpose, tech stack, workflow, data model overview

### 🏗️ [ARCHITECTURE_PATTERNS.md](./ARCHITECTURE_PATTERNS.md)
Detailed architectural patterns and implementation approaches.
- **Use when:** Implementing specific features or solving technical problems
- **Contains:** Upload flow, real-time updates, presigned URLs, Lambda patterns, error handling

### 📊 [DATA_MODEL.md](./DATA_MODEL.md)
Complete data model reference with GraphQL schemas.
- **Use when:** Working with database, GraphQL, or data structures
- **Contains:** Schema evolution, field descriptions, relationships, query examples

### 📈 [DEVELOPMENT_STAGES.md](./DEVELOPMENT_STAGES.md)
Incremental development plan broken into 8 stages.
- **Use when:** Planning work or checking what to build next
- **Contains:** Stage-by-stage implementation guide with success criteria

### 🚀 [STAGE_1_GUIDE.md](./STAGE_1_GUIDE.md)
Detailed implementation guide for Stage 1 (current stage).
- **Use when:** Starting development or implementing Stage 1
- **Contains:** Step-by-step instructions, code examples, testing checklist

### ⚡ [QUICK_REFERENCE.md](./QUICK_REFERENCE.md)
Cheat sheet with commands and code snippets.
- **Use when:** Need quick command reference or common code patterns
- **Contains:** CLI commands, code snippets, debugging tips

## Reading Order

### For New Agents/Developers
1. **PROJECT_OVERVIEW.md** - Understand what we're building
2. **DEVELOPMENT_STAGES.md** - See the roadmap
3. **STAGE_1_GUIDE.md** - Start implementing
4. **QUICK_REFERENCE.md** - Keep handy for commands

### For Implementation
1. **STAGE_1_GUIDE.md** - Current implementation steps
2. **ARCHITECTURE_PATTERNS.md** - Refer to patterns as needed
3. **DATA_MODEL.md** - When working with data structures
4. **QUICK_REFERENCE.md** - For syntax and commands

### For Troubleshooting
1. **QUICK_REFERENCE.md** - Check troubleshooting section
2. **ARCHITECTURE_PATTERNS.md** - Review relevant pattern
3. **STAGE_1_GUIDE.md** - Check common issues section

## Quick Start

**Current Status:** Stage 1 - Basic Upload & Stub Processing

**What to do next:**
1. Read PROJECT_OVERVIEW.md to understand the app
2. Follow STAGE_1_GUIDE.md to implement the first working version
3. Reference QUICK_REFERENCE.md for commands as needed

**Success Criteria for Stage 1:**
- [ ] Video uploads from mobile device
- [ ] Upload progress bar works
- [ ] Lambda triggers on upload
- [ ] Dummy results appear after ~10 seconds
- [ ] Results display in app

## Key Technologies

- **Frontend:** React Native + Expo
- **Backend:** AWS Amplify (Auth, Storage, API) - Amplify Gen 1 Only
- **Database:** DynamoDB (via AppSync)
- **Processing:** Lambda, Step Functions (later), MediaConvert (later)
- **Real-time:** GraphQL Subscriptions

## Architecture Principles

1. **Incremental Development** - Each stage is deployable
2. **Real-time First** - Use subscriptions, not polling
3. **User-centric Auth** - Owner-based access control
4. **Testable** - Stub processing for faster iteration
5. **Scalable** - Designed for production from the start

## Project Structure

```
roma-t/
├── .cursor/                 # THIS DOCUMENTATION FOLDER
│   ├── README.md
│   ├── PROJECT_OVERVIEW.md
│   ├── ARCHITECTURE_PATTERNS.md
│   ├── DATA_MODEL.md
│   ├── DEVELOPMENT_STAGES.md
│   ├── STAGE_1_GUIDE.md
│   └── QUICK_REFERENCE.md
├── src/                     # React Native app source
├── amplify/                 # Amplify backend config
├── aws-exports.js          # Amplify config (auto-generated)
├── App.js                  # Main app entry
└── package.json
```

## Development Workflow

### Daily Workflow
1. Check current stage in DEVELOPMENT_STAGES.md
2. Follow implementation steps in stage guide
3. Reference ARCHITECTURE_PATTERNS.md for patterns
4. Use QUICK_REFERENCE.md for commands
5. Test against success criteria

### When Stuck
1. Check QUICK_REFERENCE.md troubleshooting section
2. Review relevant pattern in ARCHITECTURE_PATTERNS.md
3. Verify data model in DATA_MODEL.md
4. Check CloudWatch logs (command in QUICK_REFERENCE.md)

### Before Moving to Next Stage
1. Complete all success criteria checkboxes
2. Run manual tests from stage guide
3. Commit working code
4. Read next stage in DEVELOPMENT_STAGES.md

## Important Notes

### Stage 1 Specific
- **No authentication yet** - Everything is public/guest access
- **No database yet** - Just S3 storage
- **Dummy processing** - Lambda waits 10 seconds and returns fake data
- **Polling for results** - Not using GraphQL subscriptions yet

### What Changes in Future Stages
- **Stage 2:** Add GraphQL API and real-time subscriptions
- **Stage 3:** Add user-selected date parameter
- **Stage 4:** Add authentication (users, private storage)
- **Stage 5:** Real video processing (not dummy data)
- **Stage 6:** Image generation
- **Stage 7:** Video generation
- **Stage 8:** Production polish

## Getting Help

### Common Questions
- "What should I build first?" → See STAGE_1_GUIDE.md
- "How do I upload videos?" → See ARCHITECTURE_PATTERNS.md Pattern 1
- "What's the data model?" → See DATA_MODEL.md
- "What command do I run?" → See QUICK_REFERENCE.md
- "How do I test this?" → See stage guide's Testing Checklist

### Debugging Resources
- CloudWatch Logs: `amplify console function`
- AppSync Queries: `amplify console api`
- S3 Bucket: `amplify console storage`
- All commands in QUICK_REFERENCE.md

## Project Philosophy

**Build incrementally, test early, iterate quickly.**

Each stage adds value while remaining deployable. We validate hard technical challenges (upload, real-time updates) early, and defer complex decisions (video generation approach) until we have working foundation.

**Stub before real implementation.**

Stage 1 uses dummy processing so we can test the full workflow without implementing complex video analysis. This lets us iterate on UX and architecture quickly.

**Document patterns, not just code.**

These docs explain *why* we use certain patterns, not just *what* to build. This helps agents make good decisions when requirements change.

## Feedback & Updates

As the project evolves:
- Update success criteria checkboxes in stage guides
- Add new patterns to ARCHITECTURE_PATTERNS.md as discovered
- Expand QUICK_REFERENCE.md with frequently needed snippets
- Keep DATA_MODEL.md in sync with actual schema

---

**Ready to start?** → Open STAGE_1_GUIDE.md and begin implementation!
