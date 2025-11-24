# Deployment Guide (Simplified)

Since you are manually uploading files, I have simplified the process to make it foolproof.

## Step 1: Upload Files to GitHub
1.  Go to your GitHub repository.
2.  Click **Add file** -> **Upload files**.
3.  **IMPORTANT:** Drag and drop **ALL** the files from your local folder `d:\AntiGravity Projeect\tagging tool` into the GitHub page.
    *   **Crucial:** Make sure the file named `app_build.html` is uploaded. This is your entire app.
4.  Commit the changes.

## Step 2: Deploy on Streamlit Cloud
1.  Go to [share.streamlit.io](https://share.streamlit.io/).
2.  If you already created the app, go to its settings and **Reboot** it.
3.  If creating a new app:
    *   Repository: Your repo
    *   Main file path: `streamlit_app.py`
    *   Click **Deploy**.

## Troubleshooting
*   If you see "Build file 'app_build.html' not found", it means `app_build.html` was not uploaded to the main folder of your GitHub repo. Check your repo files and upload it if missing.
