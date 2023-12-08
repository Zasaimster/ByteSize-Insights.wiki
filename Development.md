# Local Development

# Deploying the Application on Vercel
The Next.js frontend is deployed on Vercel. The following steps can be followed to deploy it:
 1. Create an account at https://vercel.com/
 2. Create a new project. Give it a relevant title like "bytesize-insights-frontend"
 3. Select "Import Git Repository" and select GitHub. This will prompt you to sign in with your GitHub account and grant permissions to Vercel in your repository.
 4. Once Vercel has permissions to your GitHub account, select this repository. You may need to fork this repository so that Vercel can access a version of it on your GitHub account.
 5. Under "Framework Preset" select "Next.js". Set the root directory to *frontend/byte-size*
 6. The default build and output settings can be used. Click deploy and view your hosted frontend! [Here](https://byte-size-insights.vercel.app/) is an example of what the deployed frontend should look like.

The FastAPI backend is also deployed on Vercel. The following steps can be followed to deploy it:
 1. Navigate to you Vercel account and create a new project. Give it a relevant title like "bytesize-insights-backend"
 2. Your GitHub account should already be linked to Vercel. Select this repository from the list of repositories.
 3. Under "Framework Preset" select "Other". Set the root directory to *backend/*
 4. Configure the build settings to run *python main.py*. Click deploy and try out your hosted backend API!