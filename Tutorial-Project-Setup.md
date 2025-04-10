# Tutorial: Project Setup

This tutorial provides detailed steps for setting up your project after forking the template. We'll cover customizing the experiment, working with the mock database, and preparing for deployment.

## Initial Setup

If you haven't forked and installed the template yet, follow these steps:

1. Fork the template repository:

   - Go to the template repository
   - Click `Use this template`
   - Select `Create a new repository`

2. Clone your fork:

   ```shell
   git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git my-experiment
   cd my-experiment
   ```

3. Install dependencies:
   ```shell
   corepack enable
   yarn set version stable
   yarn install
   ```

## Customizing Your Experiment

### Updating Configuration

1. Open `hosting/src/appConfig.ts` in your editor

2. Update the contact information:

   ```typescript
   export const contactInfo: Record<'name' | 'email', string> = {
     name: 'Your Name',
     email: 'your.email@example.com',
   }
   ```

3. Leave the debug and mock database settings enabled during development:
   ```typescript
   export const debuggingMode: boolean = true
   export const simulateMockDatabase: boolean = true
   ```

### Understanding the Sample Experiment

The template includes a simple reaction time experiment in `hosting/src/experiment.ts`:

1. Participants are shown blue or orange circles
2. They press 'F' for blue circles and 'J' for orange circles
3. The experiment measures response time and accuracy

This serves as a working example that you can modify for your own experiment.

## Running Your Experiment Locally

1. Start the development server:

   ```shell
   yarn dev
   ```

2. Open your browser to the local URL (usually http://localhost:5173)

3. You should see a welcome screen with a "Let's Go!" button

4. Click the button to run through the sample experiment

5. When in debug mode with the mock database, you'll see a "Debug Panel" button that shows the data being stored

## Using the Mock Database

The template comes with a mock database adapter that mimics Firestore functionality without requiring a Firebase project. This is enabled by default with `simulateMockDatabase = true`.

Benefits of the mock database:

- No need to set up Firebase immediately
- Faster development iteration
- Data visible in the Debug Panel
- Helps understand the data structure before deployment

### Viewing Stored Data

1. Start your experiment with `yarn dev`
2. Complete the experiment
3. Click the "Debug Panel" button to see the stored data
4. The panel shows the full data structure, including:
   - User identification
   - Trial data
   - Client information
   - Timestamps

## Modifying the Experiment

Let's make a simple change to the experiment to get you started:

1. Open `hosting/src/experiment.ts`

2. Find the welcome message (around line 124):

   ```typescript
   const welcome = {
     type: jsPsychHtmlKeyboardResponse,
     stimulus: '<span class="text-xl">Welcome to the experiment. Press any key to begin.</span>',
   }
   ```

3. Change the welcome message to something personalized:

   ```typescript
   const welcome = {
     type: jsPsychHtmlKeyboardResponse,
     stimulus: '<span class="text-xl">Welcome to my custom experiment! Press any key to begin.</span>',
   }
   ```

4. Save the file and check your browser - the development server automatically reloads with your changes

## Styling Your Experiment

The template uses Tailwind CSS for styling. Here's how to use it:

1. Tailwind utility classes can be used directly in HTML:

   ```html
   <div class="flex items-center justify-center rounded-lg bg-gray-100 p-4">
     <p class="text-2xl font-bold text-blue-600">Styled content</p>
   </div>
   ```

2. Main styles are in `hosting/src/styles/main.css`

3. You can add custom CSS here or use Tailwind's utility classes in your jsPsych stimuli

## Preparing for Deployment

When you're ready to test with Firebase and deploy:

1. Complete the [[Firebase Setup]] tutorial

2. Update `hosting/src/creds.ts` with your Firebase configuration

3. Add your Prolific completion code if you're using Prolific:

   ```typescript
   export const prolificCompletionCode: string = 'YOUR-CODE-HERE'
   ```

4. Verify your changes work locally:
   - Test with the mock database (`simulateMockDatabase = true`)
   - When ready, test with Firestore (`simulateMockDatabase = false`)

## Next Steps

- Follow the [[Development Workflow]] guide to learn more about developing your experiment
- Check the [[Deployment Guide]] when you're ready to deploy
- Use the [[Data Collection]] guide to set up Prolific integration and learn about data retrieval
