# Tutorial: Project Setup

> [!WARNING]  
> This section is under construction. Some of this information is out of date with the latest release of the template. Use with caution.

This guide walks through setting up your local development environment.

## Initialize Project

1. Create and enter project directory:

```shell
mkdir exampleproj
cd exampleproj
```

2. Initialize project:

```shell
corepack enable
yarn init -2
yarn set version stable
```

Accept the defaults by pressing enter until finished.

## Install Dependencies

1. Install Firebase tools locally:

```shell
yarn add --dev firebase-tools
```

<!-- Alternatively, you can install globally:
```shell
npm install -g firebase-tools
``` -->

2. Login to Firebase:

```shell
yarn firebase login
```

3. Enable web frameworks support:

```shell
yarn firebase experiments:enable webframeworks
```

4. Initialize Firebase project:

```shell
yarn firebase init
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

```shell
cd hosting
```

2. Install essential dependencies:

```shell
yarn add --dev typescript vite
yarn add firebase
```

3. Install development packages:

```shell
yarn add --dev "@typescript-eslint/eslint-plugin" autoprefixer browserslist-to-esbuild eslint-plugin-import postcss tailwindcss vite-plugin-html
```

## Next Steps

Continue to [[Tutorial/Adding Firebase]] to implement Firebase functionality.
