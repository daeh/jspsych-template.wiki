# Tutorial: Project Setup

This guide walks through setting up your local development environment.

## Initialize Project

1. Create and enter project directory:
```bash
mkdir exampleproj
cd exampleproj
```

2. Initialize npm package:
```bash
npm init
```
Accept the defaults by pressing enter until finished.

## Install Dependencies

1. Install Firebase tools locally:
```bash
npm install --save-dev firebase-tools
```
Alternatively, you can install globally:
```bash
npm install -g firebase-tools
```

2. Login to Firebase:
```bash
npx firebase login
```

3. Enable web frameworks support:
```bash
npx firebase experiments:enable webframeworks
```

4. Initialize Firebase project:
```bash
npx firebase init
```

5. Select these options when prompted:
```
◉ Firestore: Configure security rules and indexes files for Firestore
◉ Hosting: Configure files for Firebase Hosting
```

6. Select "Use an existing project" and choose your project

7. Accept default file names

8. For web frameworks:
   - Say 'yes' to using a web framework
   - Use default folder for web application root
   - Select 'Vite'
   - Select 'TypeScript'
   - Choose your region
   - Say 'no' to automatic builds (for this tutorial)

## Install Additional Dependencies

1. Enter the hosting directory:
```bash
cd hosting
```

2. Install essential dependencies:
```bash
npm install --save-dev typescript vite
npm install firebase
```

3. Install development packages:
```bash
npm install --save-dev "@typescript-eslint/eslint-plugin" autoprefixer browserslist-to-esbuild eslint-plugin-import postcss tailwindcss vite-plugin-html
```

## Next Steps

Continue to [[Tutorial/Adding Firebase]] to implement Firebase functionality.