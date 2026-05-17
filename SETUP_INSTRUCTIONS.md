# Setup Instructions for Download ZIP Feature

## Backend Setup

The download ZIP feature requires the `archiver` package. To install it:

```bash
cd backend
npm install
```

This will install:
- `archiver@^7.0.1` - For creating ZIP archives
- `@types/archiver@^6.0.2` - TypeScript definitions

## What Was Added

### Backend (`backend/src/server.ts`)
- New endpoint: `GET /api/jobs/:jobId/download`
- Downloads all generated artifacts as a ZIP file
- Filename format: `{projectName}-{jobId}.zip`

### Frontend (`frontend/src/services/api.ts`)
- New method: `downloadAllArtifacts(jobId, projectName)`
- Triggers browser download of the ZIP file

### UI (`frontend/src/components/OutputSummary.tsx`)
- Added "📦 Download ZIP" button in the output summary header
- Styled with gradient and floating animation

## Usage

1. Complete a modernization job
2. Wait for "Transformation Complete" status
3. Click the **"📦 Download ZIP"** button
4. All artifacts will be downloaded as a single ZIP file

## Troubleshooting

If you see module errors:
1. Make sure you ran `npm install` in the backend directory
2. Restart the backend server: `npm run dev`
3. Clear any build cache if needed

The ZIP will contain all generated files:
- Source code files
- Docker configuration
- OpenAPI specs
- Tests
- Documentation
- And more!