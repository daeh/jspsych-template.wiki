# Installation

This guide walks you through setting up your development environment for the jsPsych template.

## Prerequisites

Before starting, ensure you have:
- Node.js installed
- Git installed
- A GitHub account
- A Firebase account
- VS Code (recommended) or IntelliJ IDEA/WebStorm

## Initial Setup

1. Fork the template repository:
   - Go to the template repository
   - Click `Use this template`
   - Select `Create a new repository`

2. Clone your fork:
```bash
git clone --branch main https://github.com/YOUR-USERNAME/YOUR-REPO.git your-project-name
cd your-project-name
```

## Installing Dependencies

### Setting Up Yarn
If you're new to Yarn:
```bash
# Install corepack globally
npm install -g corepack

# Enable corepack
corepack enable

# Set yarn version
yarn set version stable

# Install dependencies
yarn install
```

## IDE Configuration

### VS Code Setup
1. Install required extensions:
   - ESLint
   - Prettier - Code formatter
   - Tailwind CSS IntelliSense

2. Open the workspace:
   - File > Open Workspace from File...
   - Select `VSCodeProject.code-workspace`

### IntelliJ IDEA/WebStorm Setup
1. Enable ESLint:
   - Settings > Languages & Frameworks > JavaScript > Code Quality Tools > ESLint
   - Enable "Automatic ESLint configuration"
   - Enable "Run eslint --fix on save"
   - Add to "Run for files": `{**/*,*}.{ts,mts,cts,tsx,mtsx,js,mjs,cjs,jsx,mjsx,html,vue}`

2. Enable Prettier:
   - Settings > Languages & Frameworks > JavaScript > Prettier
   - Enable "Automatic Prettier configuration"
   - Enable "Run on save"
   - Add to "Run for files": `{**/*,*}.{ts,mts,cts,tsx,mtsx,js,mjs,cjs,jsx,mjsx,json,html,css,scss,vue,astro}`

## Verifying Installation

1. Start the development server:
```bash
yarn dev
```

2. Open your browser to the URL shown in the terminal (usually `http://localhost:5173`)

3. You should see the template homepage with Vite and TypeScript logos

## Next Steps

- Continue to [[Firebase Setup]] to configure your backend
- Check out the [[Development Workflow]] to start building your experiment