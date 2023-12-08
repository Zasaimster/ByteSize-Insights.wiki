# How to Access Key Features
We expect users interesting in monitoring their favorite repositories to use this website. There is just the hosted website for the users which can be accessed [here]([byte-size-insights.vercel.app/](https://byte-size-insights.vercel.app/)).

To use the app, these users should first create an account or login, which is accessible via a button at the top right of the screen on the landing page.

<img width="211" alt="image" src="https://github.com/Zasaimster/ByteSize-Insights/assets/43976583/d77be9a9-245c-40bb-b1be-49a07ef825a5">

Once logged in via Google OAuth, users should see their home page of repositories. Our intended users should be able to access the repositories they wish to see and view their last week's summaries. 

This is an example summary from the React repository:

<img width="1333" alt="image" src="https://github.com/Zasaimster/ByteSize-Insights/assets/43976583/5e62a9f4-fad8-4c72-b82a-82a095c5a153">


# Application Walkthrough
Users will see a landing page when they first get onto the website. 

<img width="1361" alt="image" src="https://github.com/Zasaimster/ByteSize-Insights/assets/43976583/1b959ad0-9083-496b-aac6-fd6bc89f396d">


There is not much to do here besides signing up or logging in. When clicking this button at the top right of the screen, users will see this modal:

<img width="459" alt="image" src="https://github.com/Zasaimster/ByteSize-Insights/assets/43976583/aead8c3c-2913-4366-8b3b-0ac1b0d45d3d">

A user should now sign in. If they sign in successfully with the Google OAuth service, they should see a new screen which displays all of the application's current repositories alongside their current subscribed repositories. This is what it will initially look like before subscribing to any repositories:

<img width="1347" alt="image" src="https://github.com/Zasaimster/ByteSize-Insights/assets/43976583/74a2c902-c3ad-4cec-99d9-bcc790d16874">

If a user wants to subscribe to a repository, they can do so by clicking the "Subscribe" button on a repository. This button is located in the middle of the element card:

<img width="849" alt="image" src="https://github.com/Zasaimster/ByteSize-Insights/assets/43976583/233e1422-2737-49b0-8161-9f4802bd1264">


Now, users should be able to see repositories that they subscribed to. For example, after subscribing to the MongoDB repository, the screen updates to show this:

<img width="861" alt="image" src="https://github.com/Zasaimster/ByteSize-Insights/assets/43976583/89dec5f6-120a-4fe2-82b5-7ea810196beb">


This information is also updated in the backend to reflect the user's new subscribed to repositories, which will now be added to their next weekly email update.

Users can also view the summarized PRs of any of the listed repositories. For example, if they click on the "View" button for MongoDB, they will see this page:

<img width="1319" alt="image" src="https://github.com/Zasaimster/ByteSize-Insights/assets/43976583/5686d887-cc7d-4d4f-9c20-6455ac569aca">


This page contains a list of the summaries, the dates they occurred on, and the respective title. If a user scrolls through, they will see PRs in descending order!
