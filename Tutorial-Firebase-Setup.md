# Tutorial: Firebase Setup

> [!WARNING]  
> This section is under construction. Some of this information is out of date with the latest release of the template. Use with caution.

This guide walks through creating and configuring your Firebase project step by step.

## Creating a Firebase Project

1. Go to the [Firebase Console](https://console.firebase.google.com)

2. Click on **Add project** and you'll see this screen:
   ![Firebase Add Project](assets-readme/image-20231020121720148.png)

3. Enter a project name (e.g., `phillab-demo`)

4. Click **Continue**

5. Choose whether to enable Google Analytics (optional for this tutorial)

6. You'll be taken to the project dashboard:
   ![Firebase Dashboard](assets-readme/image-20231022224836551.png)

## Setting Up Firestore

1. In the Firebase Console:

   - Click on **Cloud Firestore** (or **All products** > **Cloud Firestore**)
   - Click **Create Database**

2. Choose settings:

   - Select "Start in production mode"
   - Choose your database location/region

3. You'll see the empty database view:
   ![Firestore View](assets-readme/image-20231022225323956.png)

## Configuring Authentication

1. In Firebase Console:

   - Go to **Authentication**
   - Click **Get Started**

2. You'll see authentication options:
   ![Auth Options](assets-readme/image-20231022225445313.png)

3. Enable Anonymous authentication:
   - Click on **Anonymous**
   - Toggle to enable
   - Click **Save**
     ![Anonymous Auth](assets-readme/image-20231022225551902.png)

## Getting Configuration Details

1. Go to **Project Settings** (gear icon)

2. Click the web platform icon (`</>`)
   ![Web Config](assets-readme/image-20231020133910205.png)

3. Register your app:

   - Enter app nickname
   - Check "Also set up Firebase Hosting"
   - Click **Register app**
     ![Register App](assets-readme/image-20231022232850878.png)

4. Copy your configuration:
   ![Firebase Config](assets-readme/image-20231022233147727.png)

Save this configuration - you'll need it in the [[Tutorial/Project Setup]] phase.

## Next Steps

Continue to [[Tutorial/Project Setup]] to set up your local development environment.
