# Development Workflow

> [!WARNING]  
> This section is under construction. Some of this information is out of date with the latest release of the template. Use with caution.

This guide covers the day-to-day development process for your experiment.

## Local Development

### Starting Development Server

```shell
yarn dev
```

This starts a Vite development server with hot module replacement (HMR).

### Development Modes

The template provides two development modes in `config.ts`:

```typescript
const debug = true // Enables verbose console output
const mock = true // Uses mock database instead of Firestore
```

#### Debug Mode

- Enable via `debug = true` or add `?debug` to URL
- Provides detailed console logging
- Useful for development and troubleshooting

#### Mock Mode

- Enable via `mock = true`
- Uses local database emulator
- Allows development without Firebase setup
- Data writes to `exptData-dbug` instead of `exptData`

## Project Structure

```
├── hosting/
│   ├── src/
│   │   ├── config.ts           # Configuration settings
│   │   ├── creds.ts           # Firebase credentials
│   │   ├── utils.ts           # Firebase utility functions
│   │   ├── main.ts            # Main application entry
│   │   └── style.css          # Global styles
│   ├── public/                # Static assets
│   ├── .eslintrc.cjs         # ESLint configuration
│   ├── postcss.config.js     # PostCSS configuration
│   ├── tailwind.config.js    # Tailwind CSS configuration
│   ├── tsconfig.json         # TypeScript configuration
│   └── vite.config.js        # Vite configuration
└── firestore.rules           # Firestore security rules
```

## Development Tasks

### Code Formatting

Format code using ESLint and Prettier:

```shell
yarn lint
```

### Building for Production

Create production build:

```shell
yarn build
```

### Type Checking

Run TypeScript compiler:

```shell
tsc --project tsconfig.json --noEmit
```

## Working with Firebase

### Data Structure

The template uses three Firestore collections:

- `exptData`: Participant response data
- `userData`: User settings and progress
- `sharedData`: Shared experiment configuration

### Basic Data Operations

#### Initialize User Data

```typescript
await initData()
```

#### Save Trial Data

```typescript
await saveTrialData(responseData)
```

## Testing

### Local Testing Checklist

1. Test with mock database enabled
2. Test with real Firestore connection
3. Verify data storage
4. Check browser console for errors
5. Test different screen sizes
6. Validate Prolific integration

### Cross-browser Testing

Test your experiment in:

- Chrome (primary)
- Firefox
- Safari
- Edge

## Common Issues

### Hot Module Replacement (HMR) Issues

If changes aren't reflecting:

1. Clear browser cache
2. Restart Vite server
3. Check browser console for errors

### Firebase Connection Issues

1. Verify `firebaseConfig.ts` values
2. Check Firestore rules
3. Confirm Authentication settings

## Next Steps

- Learn about [[Deployment Guide]]
- Set up [[Data Collection]]
