# Data Collection

This guide covers integrating with Prolific for participant recruitment and retrieving experimental data from Firestore.

## Prolific Integration

[Prolific](https://www.prolific.co/) is a platform for recruiting participants for research studies. This template includes built-in support for Prolific integration.

### Setting Up a Prolific Study

1. Create an account on Prolific if you don't have one
2. Create a new study:
   - Go to the Prolific researcher dashboard
   - Click "New Study"
   - Fill in study details, compensation, etc.

3. Configure URL parameters to pass Prolific IDs to your experiment:
   - In the "Study Link" section, add your Firebase URL (e.g., `https://your-project.web.app`)
   - Enable "I'll use URL parameters"
   - Check the boxes for the parameters you want to include:
     - `PROLIFIC_PID` (Participant ID)
     - `STUDY_ID` (Study ID)
     - `SESSION_ID` (Session ID)

   ![Prolific URL Parameters](../assets-readme/Prolific_param.png)

### Adding Prolific Completion Code

1. On Prolific, generate a completion code for your study
2. Add this code to your project:
   - Open `hosting/src/creds.ts`
   - Update the `prolificCompletionCode` value:
   ```typescript
   export const prolificCompletionCode: string = 'YOUR-COMPLETION-CODE'
   ```

### How Prolific Integration Works

The template automatically:

1. Captures Prolific parameters from the URL and stores them with participant data
2. Shows the completion code to participants at the end of the experiment
3. Redirects participants back to Prolific

When running in development mode (`debuggingMode = true`), the completion flow is simulated without actually redirecting to Prolific.

## Data Structure

The template stores data in Firestore using the following structure:

### Production Data Collections
- `exptData/{uid}` - Main experimental data
- `sharedData/{docId}` - Shared experiment configuration

### Development Data Collections (with `-dbug` suffix)
- `exptData-dbug/{uid}` - Development experimental data
- `sharedData-dbug/{docId}` - Development shared configuration

The `-dbug` suffix ensures development data doesn't mix with production data.

### Data Format

Each participant's record typically includes:

```javascript
{
  // User identification
  "firebaseUId": "anonymous-user-id",
  "prolificPId": "prolific-participant-id",
  "prolificStudyId": "prolific-study-id",
  "prolificSessionId": "prolific-session-id",
  
  // Version information
  "version": "1.0.0",
  "gitHash": "git-commit-hash",
  
  // Experiment metadata
  "dateInit": Timestamp,
  "dataComplete": Timestamp,
  "debug": false,
  
  // Client information
  "clientInfo": {
    "browser": { /* browser details */ },
    "os": { /* OS details */ },
    "windowSize": { /* screen dimensions */ }
  },
  
  // Trial data
  "trials": [
    { /* trial 1 data */ },
    { /* trial 2 data */ },
    // ...
  ],
  
  // May contain partial data
  "trialsPartial": [
    { /* incrementally saved trial data */ }
  ]
}
```

## Data Retrieval

The template includes a Python script to retrieve data from Firestore.

### Prerequisites

1. Install Python 3.6+ if not already installed
2. Install Firebase Admin SDK:
   ```shell
   pip install firebase-admin
   ```

### Firebase Admin SDK Credentials

To access Firestore data, you need admin credentials:

1. Go to Firebase Console > Project Settings > Service accounts
2. Click "Generate new private key"
3. Save the JSON file securely (never commit this to git!)

### Using the Data Retrieval Script

Run the script from the command line:

```shell
python scripts/retrieve_data.py \
    --cred "path/to/firebase-adminsdk.json" \
    --out "path/to/output/directory" \
    --collection 'exptData' 'sharedData'
```

Parameters:
- `--cred`: Path to your Firebase admin credentials
- `--out`: Directory where data should be saved (will be created)
- `--collection`: Firestore collections to download

For development data, use:
```shell
python scripts/retrieve_data.py \
    --cred "path/to/firebase-adminsdk.json" \
    --out "path/to/output/directory" \
    --collection 'exptData-dbug' 'sharedData-dbug'
```

### Secure Credential Storage

Never commit Firebase Admin SDK credentials to git. Instead:

1. Store the credentials file in a secure location outside your repository
2. Consider using an encrypted disk image or password manager
3. Set up strict access controls for production data

## Analysis Pipeline

Once you've retrieved the data, you can analyze it using your preferred tools:

### Python Example

```python
import json
import pandas as pd

# Load the exported JSON data
with open('path/to/exptData.json', 'r') as f:
    data = json.load(f)

# Convert to DataFrame
all_trials = []
for participant_id, participant_data in data.items():
    for trial in participant_data.get('trials', []):
        trial_data = {
            'participant_id': participant_id,
            'prolific_id': participant_data.get('prolificPId', ''),
            'version': participant_data.get('version', ''),
            **trial
        }
        all_trials.append(trial_data)

df = pd.DataFrame(all_trials)

# Basic analysis
print(f"Number of participants: {len(data)}")
print(f"Number of trials: {len(df)}")
print(f"Average accuracy: {df['correct'].mean():.2f}")
```

## Data Privacy and Security

Consider these best practices:

1. Keep participant identifiers separate from experimental data when possible
2. Use anonymous IDs rather than personally identifiable information
3. Store admin credentials securely
4. Follow institutional guidelines for data storage and privacy
5. Regularly backup your data

## Next Steps

- Return to the [[Development Workflow]] to continue building your experiment
- Explore the [[Deployment Guide]] for more deployment options