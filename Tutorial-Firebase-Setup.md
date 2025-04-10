# Tutorial: Firebase Setup

This tutorial provides a step-by-step guide to creating and configuring a Firebase project for your experiment. The screenshots will help you navigate the Firebase Console even if you're completely new to it.

## What is Firebase?

Firebase is a platform developed by Google that provides various services to help you build and grow web and mobile applications. For this template, we use two key Firebase services:

- **Firebase Hosting**: To serve your experiment on the web
- **Firestore Database**: To store participant data

## Creating a Firebase Project

1. Go to the [Firebase Console](https://console.firebase.google.com)

2. Click on **Add project**:
   ![Firebase Add Project](../assets-readme/image-20231020121720148.png)

3. Enter a project name (e.g., `my-jspsych-experiment`)

4. Choose whether to enable Google Analytics (optional for this tutorial)

5. Click **Create project**

6. Wait for the project to be created, then click **Continue**

## Setting Up Firestore Database

1. In the Firebase Console sidebar, click on **Build** and then select **Firestore Database**:
   ![Firestore Menu](../assets-readme/image-20231022224836551.png)

2. Click **Create Database**

3. Choose security rules:

   - Select **Start in production mode**
   - This is secure since we'll define our own rules later

4. Choose your database location/region:

   - Select the region closest to your participants
   - Click **Enable**

5. You'll see the empty database view:
   ![Firestore View](../assets-readme/image-20231022225323956.png)

## Configuring Authentication

1. In the Firebase Console sidebar, click on **Build** and then select **Authentication**

2. Click **Get Started**

3. You'll see authentication options:
   ![Auth Options](../assets-readme/image-20231022225445313.png)

4. Locate and click on the **Anonymous** provider

5. Toggle the switch to **Enable**:
   ![Anonymous Auth](../assets-readme/image-20231022225551902.png)

6. Click **Save**

## Registering Your Web Application

1. In the Firebase Console, click on the **Project settings** (gear icon)

2. In the **Your apps** section, click the web platform icon (`</>`):
   ![Web Config](../assets-readme/image-20231020133910205.png)

3. Register your app:

   - Enter an app nickname (e.g., "My jsPsych Experiment")
   - Check "**Also set up Firebase Hosting**"
   - Click **Register app**
     ![Register App](../assets-readme/image-20231022232850878.png)

4. You'll see steps for adding Firebase to your web app. Look for the `firebaseConfig` object:
   ![Firebase Config](../assets-readme/image-20231022233147727.png)

5. Copy this entire configuration object - you'll need it for your project

## Adding Firebase Configuration to Your Project

1. Open your project in your code editor

2. Locate and open the file `hosting/src/creds.ts`

3. Replace the `firebaseCred` object with your copied configuration:
   ```typescript
   export const firebaseCred: FirebaseOptions = {
     apiKey: 'your-api-key',
     authDomain: 'your-project-id.firebaseapp.com',
     projectId: 'your-project-id',
     storageBucket: 'your-project-id.appspot.com',
     messagingSenderId: 'your-sender-id',
     appId: 'your-app-id',
     measurementId: 'your-measurement-id', // if present
   }
   ```

## Deploying Firestore Rules

1. In your terminal, navigate to your project directory

2. Deploy the Firestore security rules (these are already defined in the template):

   ```shell
   yarn deploy-rules
   ```

3. You'll be prompted to log in to Firebase if you haven't already

4. Verify the rules were deployed successfully

## Testing Your Firebase Setup

1. Continue using the mock database for local development:

   - Keep `simulateMockDatabase = true` in `appConfig.ts`

2. When you're ready to test with the real Firestore:
   - Change to `simulateMockDatabase = false` in `appConfig.ts`
   - Start your development server: `yarn dev`
   - Complete a test run of your experiment
   - Check in the Firebase Console > Firestore Database to verify data is being saved

## Next Steps

Now that you've set up Firebase, you can:

1. Continue developing your experiment with `yarn dev`
2. When ready to deploy, follow the [[Deployment Guide]]
3. Set up Prolific integration using the [[Data Collection]] guide
