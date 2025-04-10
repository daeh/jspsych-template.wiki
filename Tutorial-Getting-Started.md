# Tutorial: Getting Started

This tutorial will walk you through creating a jsPsych experiment using this template, from setup to deployment. The tutorial is designed for beginners with little to no experience in web development.

## What You'll Learn

- How to set up the development environment
- How to use the mock database for local development
- How to create a Firebase project and configure Firestore
- How to build a basic experiment with jsPsych
- How to deploy your experiment
- How to integrate with Prolific and collect data

## Prerequisites

Before starting this tutorial, make sure you have:

- **Node.js** installed (LTS version recommended)
- **Git** installed
- A **code editor** (VS Code recommended)
- Basic familiarity with the command line

## Quick Start

If you're experienced with web development, follow these quick steps:

1. Fork the template and clone it locally
2. Install dependencies with `yarn install`
3. Start the development server with `yarn dev`
4. Customize `appConfig.ts` and `experiment.ts`
5. When ready, create a Firebase project and add credentials to `creds.ts`
6. Deploy with `yarn release`

## Tutorial Sections

Follow these steps in order for a comprehensive walkthrough:

1. **Installation**

   - Begin with the [[Installation]] guide to set up your environment
   - Install the required tools and fork the template

2. **Development**

   - Follow the [[Development Workflow]] to understand the project structure
   - Learn how to customize the experiment and work with jsPsych

3. **Firebase Setup**

   - When you're ready to deploy, complete the [[Firebase Setup]] steps
   - Create a Firebase project and configure Firestore

4. **Deployment**

   - Use the [[Deployment Guide]] to deploy your experiment
   - Learn about version tracking and monitoring

5. **Data Collection**
   - Set up Prolific integration with the [[Data Collection]] guide
   - Learn how to retrieve and analyze your experimental data

## Where to Get Help

If you encounter issues while following this tutorial:

- Check the [jsPsych documentation](https://www.jspsych.org/7.0/) for plugin-specific help
- Visit the [Firebase documentation](https://firebase.google.com/docs) for Firebase-related questions
- Search for error messages on Stack Overflow
- Reach out to the community on the [jsPsych forum](https://github.com/jspsych/jsPsych/discussions)

## Next Steps

Continue to the [[Installation]] guide to start setting up your development environment.
