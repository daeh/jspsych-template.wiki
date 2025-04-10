# Development Workflow

This guide covers the day-to-day development process for your jsPsych experiment.

## Project Structure

The template has the following key directories and files:

```
jspsych-template/
├── hosting/                    # Main web application directory
│   ├── src/                    # Source code
│   │   ├── appConfig.ts        # Configuration settings
│   │   ├── creds.ts            # Firebase credentials
│   │   ├── experiment.ts       # jsPsych experiment definition
│   │   ├── globalVariables.ts  # Global settings and utilities
│   │   ├── main.ts             # Entry point 
│   │   ├── images/             # Experiment images
│   │   ├── lib/                # Helper libraries
│   │   │   ├── databaseAdapterFirestore.ts  # Real database adapter
│   │   │   ├── databaseAdapterMock.ts       # Mock database adapter
│   │   │   ├── databaseAuth.ts              # Authentication
│   │   │   ├── databaseUtils.ts             # Database utilities
│   │   │   └── mockDatabase.ts              # Mock database implementation
│   │   └── styles/             # CSS styles
│   ├── types/                  # TypeScript type definitions
│   └── public/                 # Static assets
├── firebase.json               # Firebase configuration
├── firestore.rules             # Firestore security rules
├── scripts/                    # Helper scripts
│   ├── releaseScript.mjs       # Deployment script
│   └── retrieve_data.py        # Data retrieval script
├── vite.config.mts             # Vite configuration
└── package.json                # Project dependencies
```

## Local Development

### Starting the Development Server

```shell
yarn dev
```

This starts a Vite development server with hot module replacement (HMR), which automatically reloads when you make changes to your code.

### Development Configuration

The template uses two key settings in `appConfig.ts`:

```typescript
// Enable verbose console outputs
export const debuggingMode: boolean = true

// Use mock database instead of Firestore
export const simulateMockDatabase: boolean = true
```

#### Debug Mode

- Enabled by default (`debuggingMode = true`)
- Can also be enabled via URL parameter (`?debug=true`)
- Provides detailed console logging
- Shows the Debug Panel when using the mock database
- Keeps mock data separate from production data by using `-dbug` collections

#### Mock Database

- Enabled by default (`simulateMockDatabase = true`)
- Allows development without Firebase setup
- Mimics Firestore functionality
- Can be disabled to test with real Firestore (`simulateMockDatabase = false`)

### URL Parameters

The application can be controlled via URL parameters:

- `?debug=true` or `?debug=false` - Override debug setting
- `?mock=true` or `?mock=false` - Override mock database setting
- Prolific parameters (`PROLIFIC_PID`, `STUDY_ID`, `SESSION_ID`) - Automatically collected

### Building for Different Environments

```shell
# Development build
yarn build:dev

# Production build (includes linting and type checking)
yarn build:prod
```

## Working with jsPsych

The template uses [jsPsych](https://www.jspsych.org/), a JavaScript library for creating behavioral experiments.

### Experiment Structure

The main experiment is defined in `experiment.ts`. It follows this pattern:

1. Initialize jsPsych with event handlers:
   ```typescript
   const jsPsych = initJsPsych({
     on_data_update: function(data) {
       // Save data incrementally
     },
     on_finish: function(data) {
       // Save complete dataset
     }
   });
   ```

2. Define the timeline of trials:
   ```typescript
   const timeline = [];
   
   // Add trials to the timeline
   timeline.push({
     type: jsPsychHtmlKeyboardResponse,
     stimulus: 'Welcome to the experiment!'
   });
   ```

3. Run the experiment:
   ```typescript
   await jsPsych.run(timeline);
   ```

### Saving Data

The template handles data saving automatically:

- During the experiment: `saveTrialDataPartial()` saves individual trial data
- At the end: `saveTrialDataComplete()` saves the complete dataset

## Code Quality Tools

### Linting and Formatting

```shell
# Format and lint code, check types
yarn lint

# Check without making changes
yarn lint:dry
```

This runs:
- Prettier for code formatting
- ESLint for code quality
- TypeScript for type checking

### TypeScript Configuration

TypeScript is configured with different settings for development and production:

```shell
# Check types using development config
yarn lint:dev

# Check types using production config
yarn lint:prod
```

## Common Development Tasks

### Adding New jsPsych Plugins

1. Install the plugin:
   ```shell
   yarn add @jspsych/plugin-[name]
   ```

2. Import and use in `experiment.ts`:
   ```typescript
   import jsPsychNewPlugin from '@jspsych/plugin-[name]'
   
   // Add to timeline
   timeline.push({
     type: jsPsychNewPlugin,
     // plugin parameters
   });
   ```

### Adding Custom Stimuli

1. Place images in `hosting/src/images/`
2. Import in `experiment.ts`:
   ```typescript
   import myStimulus from './images/my-image.png'
   ```

### Customizing Styles

1. Edit the CSS in `hosting/src/styles/main.css`
2. Use Tailwind CSS utility classes in your HTML:
   ```html
   <div class="text-xl font-bold text-blue-500">
     Styled content
   </div>
   ```

## Testing Your Experiment

### Local Testing

1. Run the development server:
   ```shell
   yarn dev
   ```

2. Open your browser to the local URL (usually http://localhost:5173)

3. Click through your experiment to verify functionality

4. Check the browser console for errors or debug information

### Cross-Browser Testing

Test your experiment in multiple browsers before deployment:
- Chrome (primary development browser)
- Firefox
- Safari
- Edge

## Next Steps

- Follow the [[Deployment Guide]] to deploy your experiment
- Set up [[Data Collection]] with Prolific