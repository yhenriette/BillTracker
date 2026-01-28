# BillTracker with Google Sheets Sync

A Progressive Web App that syncs your bill tracking data to Google Sheets, accessible from any device.

## Features

- **Google Sheets Sync** - Your data stored in a private Google Sheet you control
- **Cross-Device Access** - Access your data from any device signed into Google
- **Offline Support** - Works offline with local backup, syncs when online
- **Vendor Management** - Track recurring bills with due dates
- **Payment Recording** - Log payments and track spending
- **Reports** - Monthly/yearly breakdowns and charts

## Quick Start

### Step 1: Set Up Google Cloud Project (One-Time, ~5 minutes)

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Click **Select a Project** → **New Project**
3. Name it "BillTracker" and click **Create**
4. Wait for project creation, then select it

### Step 2: Enable APIs

1. Go to **APIs & Services** → **Library**
2. Search for and enable:
   - **Google Sheets API** - Click it, then click **Enable**
   - **Google Drive API** - Click it, then click **Enable**

### Step 3: Create OAuth Credentials

1. Go to **APIs & Services** → **Credentials**
2. Click **+ CREATE CREDENTIALS** → **OAuth client ID**
3. If prompted to configure consent screen:
   - Choose **External**
   - Fill in App name: "BillTracker"
   - Add your email as User support email
   - Add your email as Developer contact
   - Click **Save and Continue** through the rest
   - On the **Test users** page, add your own email
4. Back in Credentials, click **+ CREATE CREDENTIALS** → **OAuth client ID**
5. Choose **Web application**
6. Name: "BillTracker Web"
7. Under **Authorized JavaScript origins**, add:
   - `http://localhost:8000` (for local testing)
   - Your hosted URL (e.g., `https://yourusername.github.io`)
8. Click **Create**
9. Copy the **Client ID** (looks like: `123456789-abc123.apps.googleusercontent.com`)

### Step 4: Configure the App

1. Open `index.html` in a text editor
2. Find this line near the top:
   ```javascript
   GOOGLE_CLIENT_ID: 'YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com',
   ```
3. Replace with your Client ID:
   ```javascript
   GOOGLE_CLIENT_ID: '123456789-abc123.apps.googleusercontent.com',
   ```
4. Save the file

### Step 5: Host the App

**Option A: GitHub Pages (Free)**
1. Create a GitHub repository
2. Upload all files
3. Go to Settings → Pages → Enable from main branch
4. Add `https://yourusername.github.io/reponame` to your OAuth Authorized JavaScript origins

**Option B: Local Testing**
```bash
python -m http.server 8000
# Open http://localhost:8000
```

## How It Works

### Data Storage
- When you sign in with Google, the app creates a private Google Sheet called "BillTracker Data"
- Two sheets are created: "Vendors" and "Payments"
- All data syncs automatically to this sheet
- You can view/edit the sheet directly in Google Sheets
- Data is also cached locally for offline use

### Sync Behavior
- Data syncs automatically when you add/edit/delete items
- Click the sync status indicator to manually refresh
- If offline, changes save locally and sync when back online
- Local storage serves as a backup

### Your Google Sheet Structure

**Vendors Sheet:**
| ID | Name | DueDay | Website |
|----|------|--------|---------|
| 1 | Electric Co | 15 | https://pay.electric.com |
| 2 | Internet | 1 | https://isp.com/pay |

**Payments Sheet:**
| ID | VendorID | Amount | Date | YearMonth |
|----|----------|--------|------|-----------|
| 1 | 1 | 125.50 | 2024-01-15T... | 2024-01 |
| 2 | 2 | 79.99 | 2024-01-02T... | 2024-01 |

## Troubleshooting

**"Sign in failed" error:**
- Make sure you've enabled both Google Sheets API and Google Drive API
- Check that your Client ID is correct
- Verify your domain is in Authorized JavaScript origins

**"Access blocked" error:**
- Your app is in testing mode
- Add your email to Test Users in OAuth consent screen
- Or publish the app (requires verification for external users)

**Data not syncing:**
- Check your internet connection
- Click the sync status to force a refresh
- Check browser console for errors

**Can't find the Google Sheet:**
- Search "BillTracker Data" in Google Drive
- Or go to Settings in the app and click "Open Sheet"

## Privacy & Security

- The app only accesses sheets it creates (not your other Google Sheets)
- Your Google Sheet is private unless you share it
- Data is transmitted securely over HTTPS
- You can disconnect at any time in Settings
- Deleting the app doesn't delete your Google Sheet (delete manually if desired)

## Files in This Package

```
billtracker-google/
├── index.html      # Main app with Google Sheets integration
├── manifest.json   # PWA manifest
├── sw.js          # Service worker for offline support
├── icon-192.png   # App icon
├── icon-512.png   # App icon (large)
└── SETUP.md       # This file
```

## Alternative: Using Without Google

You can use the app without Google Sign-in:
1. Click "Use Local Storage Only" on the setup screen
2. Data will be stored only on that device
3. You can connect to Google later in Settings

## Support

Having issues? Check:
1. Browser console (F12 → Console) for error messages
2. Network tab to see if API calls are failing
3. Google Cloud Console for API usage/errors
