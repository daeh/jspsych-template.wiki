# Troubleshooting Guide

This guide addresses common issues you might encounter when developing, testing, or deploying your jsPsych experiment.

## Development Issues

### "Module not found" Errors

**Problem**: Error messages like `Cannot find module '@jspsych/plugin-xyz'` or other import errors.

**Solutions**:

1. Check that the package is installed:
   ```shell
   yarn list @jspsych/plugin-xyz
   ```
2. If not found, install it:
   ```shell
   yarn add @jspsych/plugin-xyz
   ```
3. Verify import syntax matches the installed version (some plugins changed their exports in newer versions)

### Hot Reload Not Working

**Problem**: Changes to your code aren't reflected in the browser.

**Solutions**:

1. Check the terminal for errors
2. Try a hard refresh (Ctrl+F5 or Cmd+Shift+R)
3. Clear browser cache
4. Restart the development server:
   ```shell
   yarn dev
   ```

### TypeScript Errors

**Problem**: TypeScript compilation errors preventing development.

**Solutions**:

1. Check error messages carefully - they often tell you exactly what's wrong
2. Ensure you're using the correct types for jsPsych elements
3. For quick testing, you can use type assertions or `// @ts-ignore` comments (but fix properly later)
4. If needed, add custom type definitions in `hosting/types/project.d.ts`

## Firebase and Firestore Issues

### Authentication Failures

**Problem**: Error messages about authentication or unauthorized access.

**Solutions**:

1. Verify your Firebase configuration in `creds.ts` matches your Firebase project
2. Check that Anonymous Authentication is enabled in Firebase
3. Ensure Firestore rules are properly deployed:
   ```shell
   yarn deploy-rules
   ```
4. Check browser console for specific error messages

### Data Not Saving to Firestore

**Problem**: Experiment runs, but data isn't appearing in Firestore.

**Solutions**:

1. Verify `simulateMockDatabase = false` in `appConfig.ts`
2. Check browser console for error messages
3. Ensure Firestore security rules allow writes:
   ```
   match /expData/{uid} {
       allow read: if true;
       allow write: if request.auth.uid == uid;
   }
   ```
4. Verify you're looking in the correct collection (`exptData` for production or `exptData-dbug` for debug mode)

### Firebase Quota Exceeded

**Problem**: Errors about exceeding Firebase quotas.

**Solutions**:

1. Check your Firebase usage in the Firebase Console
2. Consider upgrading from the Spark (free) plan to Blaze (pay as you go)
3. Optimize your writes to reduce database operations
4. Use batch writes where possible

## Deployment Issues

### Deployment Failures

**Problem**: `yarn release` or `yarn deploy` fails.

**Solutions**:

1. Check that you're logged into Firebase:
   ```shell
   yarn firebase login
   ```
2. Verify your project is selected:
   ```shell
   yarn firebase use --add
   ```
3. Ensure you have necessary permissions in the Firebase project
4. Check for build errors by running:
   ```shell
   yarn build:prod
   ```

### Version Not Updating

**Problem**: Version number or git hash not updating in deployed app.

**Solutions**:

1. Make sure you're using `yarn release` instead of manual deployment
2. Verify git is properly initialized and you have a clean working directory
3. Check for build warnings that might indicate injection failures

## jsPsych-Specific Issues

### Experiment Not Progressing

**Problem**: Experiment gets stuck or doesn't move to the next trial.

**Solutions**:

1. Check for missing event handlers or callbacks
2. Verify that your timeline is properly constructed
3. Check for infinite loops or conditions that never resolve
4. Look for console errors that might indicate the source of the problem

### Incorrect Timing

**Problem**: Stimulus presentation or response timing seems off.

**Solutions**:

1. Remember that JavaScript timing is not perfect for millisecond precision
2. Use `performance.now()` instead of `Date.now()` for more precise timing
3. Minimize browser load by closing other tabs and applications
4. Consider using dedicated timing plugins for critical timing needs

### Media Not Loading

**Problem**: Images, audio, or video don't appear in the experiment.

**Solutions**:

1. Use the preload plugin to ensure media is loaded before needed:
   ```javascript
   const preload = {
     type: jsPsychPreload,
     images: [imgStimBlue, imgStimOrange],
   }
   timeline.push(preload)
   ```
2. Check file paths and ensure media files are in the correct location
3. Verify media imports are correctly configured in your code
4. Check browser console for 404 errors

## Browser Compatibility Issues

### Cross-Browser Differences

**Problem**: Experiment works in one browser but not another.

**Solutions**:

1. Test in multiple browsers (Chrome, Firefox, Safari, Edge)
2. Use feature detection rather than browser detection
3. Consider using polyfills for newer JavaScript features
4. Check `browserslist` configuration in `package.json`

### Mobile Device Issues

**Problem**: Experiment doesn't work correctly on mobile devices.

**Solutions**:

1. Use responsive design with Tailwind's responsive utilities
2. Test on different screen sizes using browser developer tools
3. Consider touch interactions vs. keyboard/mouse interactions
4. Adjust font sizes and button sizes for touch targets

## Data Retrieval Issues

### Cannot Access Firestore Data

**Problem**: Unable to retrieve data using the Python script.

**Solutions**:

1. Verify your Firebase Admin SDK credentials are correct
2. Check that you have sufficient permissions
3. Ensure you're targeting the correct collection names
4. For debugging, specify the `-dbug` suffix collections:
   ```shell
   python scripts/retrieve_data.py \
       --cred "path/to/firebase-adminsdk.json" \
       --out "path/to/output" \
       --collection 'exptData-dbug' 'sharedData-dbug'
   ```

### Python Script Errors

**Problem**: The `retrieve_data.py` script fails with errors.

**Solutions**:

1. Ensure Python 3.6+ is installed
2. Verify Firebase Admin SDK is installed:
   ```shell
   pip install firebase-admin
   ```
3. Check script permissions and file paths
4. Create a Python virtual environment to avoid package conflicts:
   ```shell
   python -m venv venv
   source venv/bin/activate  # on Windows: venv\Scripts\activate
   pip install firebase-admin
   ```

## Still Stuck?

If you're still experiencing issues:

1. Check the browser console (F12 or Cmd+Option+I) for error messages
2. Search for specific error messages in the [jsPsych discussions](https://github.com/jspsych/jsPsych/discussions)
3. Look for similar issues in the [Firebase documentation](https://firebase.google.com/docs)
4. Try simplifying your experiment to isolate the problem
5. Create a minimal reproduction of the issue to share when asking for help
