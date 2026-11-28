# OneDrive Integration Setup Guide

## Overview
This guide explains how to set up Microsoft OneDrive integration to import documents (Word, Excel, PowerPoint, PDF) into 2nd Brain.

## Prerequisites
- Microsoft Azure account
- Microsoft 365 or personal Microsoft account with OneDrive

## Step 1: Create Azure App Registration

1. Go to [Azure Portal](https://portal.azure.com)
2. Search for **"App registrations"** in the top search bar
3. Click **"New registration"**
4. Fill in the details:
   - **Name**: `2nd Brain OneDrive Integration` (or any name)
   - **Supported account types**: Select **"Accounts in any organizational directory and personal Microsoft accounts"**
   - **Redirect URI**: Select **Web** and enter: `http://localhost:5003/api/integrations/onedrive/callback`
5. Click **Register**

## Step 2: Get Client ID and Secret

After registration:

1. Copy the **Application (client) ID** - this is your `MICROSOFT_CLIENT_ID`
2. Go to **Certificates & secrets** in the left sidebar
3. Click **"New client secret"**
4. Add a description and choose expiry (e.g., 24 months)
5. Click **Add**
6. **IMPORTANT**: Copy the secret **Value** immediately (you won't see it again) - this is your `MICROSOFT_CLIENT_SECRET`

## Step 3: Configure API Permissions

1. Go to **API permissions** in the left sidebar
2. Click **"Add a permission"**
3. Select **Microsoft Graph**
4. Select **Delegated permissions**
5. Add these permissions:
   - `Files.Read.All` - Read all files user can access
   - `User.Read` - Sign in and read user profile
6. Click **Add permissions**

## Step 4: Configure Authentication

1. Go to **Authentication** in the left sidebar
2. Under **Platform configurations**, click **"Add a platform"** if not already added
3. Select **Web**
4. Add Redirect URI: `http://localhost:5003/api/integrations/onedrive/callback`
5. For production, also add: `https://your-domain.com/api/integrations/onedrive/callback`
6. Click **Save**

## Step 5: Set Environment Variables

Add these to your backend `.env` file:

```env
MICROSOFT_CLIENT_ID=your-client-id-here
MICROSOFT_CLIENT_SECRET=your-client-secret-here
MICROSOFT_TENANT_ID=common
MICROSOFT_REDIRECT_URI=http://localhost:5003/api/integrations/onedrive/callback
```

**Note**: Use `MICROSOFT_TENANT_ID=common` to allow both organizational and personal Microsoft accounts.

## Step 6: Connect in the App

1. Start the backend: `python app_v2.py`
2. Start the frontend: `npm run dev`
3. Go to http://localhost:3000/integrations
4. Click **Connect** on Microsoft 365
5. Sign in with your Microsoft account
6. Grant the requested permissions
7. Files will be auto-imported on first connection

## Supported File Types

- Word documents (`.docx`, `.doc`)
- Excel spreadsheets (`.xlsx`, `.xls`)
- PowerPoint presentations (`.pptx`, `.ppt`)
- PDF files (`.pdf`)

## Troubleshooting

### "Tenant does not have a SPO license"
- This means you're using an Azure organizational account without SharePoint Online license
- Solution: Use a personal Microsoft account (@outlook.com, @hotmail.com) instead

### "Redirect URI mismatch"
- The redirect URI in Azure doesn't match your backend URL
- Solution: Add the exact redirect URI to Azure App Registration > Authentication

### "client_id missing"
- Environment variables not loaded
- Solution: Check your `.env` file has `MICROSOFT_CLIENT_ID` set

## Code Files

Key files for OneDrive integration:
- `backend/connectors/onedrive_connector.py` - OneDrive API connector
- `backend/api/integration_routes.py` - OAuth callback and auto-import logic
- `frontend/components/integrations/Integrations.tsx` - Frontend UI

## API Endpoints

- `GET /api/integrations/onedrive/auth` - Start OAuth flow
- `GET /api/integrations/onedrive/callback` - OAuth callback (auto-import triggers here)
- `POST /api/integrations/onedrive/disconnect` - Disconnect integration
