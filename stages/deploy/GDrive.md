# gdrive.deploy()

Uploads your build as a zip archive to Google Drive using a service account.

## Usage

```groovy
stages {
    perforce.sync()
    ue5.build()
    gdrive.deploy()
    discord.notify()
}
```

## Prerequisites

- Python 3 installed on the build agent
- A Google Cloud service account with Drive API access
- Service account JSON key file stored as a Jenkins credential
- A Google Drive folder shared with the service account email

## Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `GDRIVE_CREDENTIALS_ID` | _(empty)_ | Jenkins credential ID for GDrive service account JSON file |
| `GDRIVE_FOLDER_ID` | _(empty)_ | Google Drive parent folder ID |
| `GDRIVE_CHUNK_MULTIPLIER` | `16` | Upload chunk size multiplier (higher = faster but more memory) |

## Credential Setup

### Creating a Service Account

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a project (or use an existing one)
3. Enable the **Google Drive API**
4. Go to **IAM & Admin > Service Accounts**
5. Create a service account
6. Create a JSON key for the service account — download the file
7. Share your Google Drive folder with the service account email (e.g., `myservice@myproject.iam.gserviceaccount.com`) with **Editor** permissions

### Adding to Jenkins

1. Navigate to your team's folder in Jenkins
2. **Credentials** > **Add Credentials**
3. **Kind**: `Secret file`
4. **File**: upload the service account JSON key
5. **ID**: e.g., `gdrive-myproject`

## How It Works

1. Zips the platform-specific build output
2. Uploads the zip to Google Drive using the `GoogleDriveUpload.py` script
3. Uses resumable uploads for reliability with large files
4. The `GDRIVE_CHUNK_MULTIPLIER` controls upload chunk size — increase for faster uploads on good connections, decrease if you see memory issues

## Finding the Folder ID

The folder ID is the last part of the Google Drive folder URL:

```
https://drive.google.com/drive/folders/1AbCdEfGhIjKlMnOpQrStUvWxYz
                                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                        This is the folder ID
```
