# Full-Stack Deployment Guide: Render & Vercel

This guide walks you through deploying the OvaCare platform. We are using **Vercel** for the React Frontend and **Render** for the Node.js Backend & Python ML API.

## Pre-requisites
1. Push your entire `OvaCare-main` code to a **GitHub** repository.
2. Ensure you have an account on [Render](https://render.com/) and [Vercel](https://vercel.com/).
3. Have your MongoDB Atlas connection string (`MONGODB_URI`) ready.

---

## Phase 1: Deploy Backend & ML API on Render

Since we've added a `render.yaml` file to your project, Render will automatically detect your configuration and deploy both backend services at once.

1. **Go to Render:** Log in to your [Render Dashboard](https://dashboard.render.com/).
2. **Create New Blueprint:** Click the **New** button at the top right and select **Blueprint**.
3. **Connect GitHub:** Link your GitHub account and select your `OvaCare-main` repository.
4. **Deploy:** Render will read the `render.yaml` file and automatically start creating two web services:
   - `ovacare-backend` (Node.js)
   - `ovacare-ml-api` (Python)
5. **Add Environment Variables:** Once the services are created, click on `ovacare-backend` in your dashboard, navigate to the **Environment** tab, and add the missing values:
   - `MONGODB_URI`: *Your MongoDB connection string*
   - `JWT_SECRET`: *A secure random string (e.g., `my_super_secret_key_123`)*
   - `GROQ_API_KEY`: *Your Groq AI API key (if you're using it)*
   - `FRONTEND_URL`: *Leave this blank for now, we'll get it from Vercel in Phase 2!*
6. **Wait for Build:** Wait for both services to finish deploying. You will get two live URLs:
   - Backend URL (e.g., `https://ovacare-backend-xxxx.onrender.com`)
   - ML API URL (e.g., `https://ovacare-ml-api-xxxx.onrender.com`)

---

## Phase 2: Deploy Frontend on Vercel

We've added a `vercel.json` inside your `frontend` folder, which ensures React Router works correctly when hosted on Vercel.

1. **Go to Vercel:** Log in to your [Vercel Dashboard](https://vercel.com/dashboard).
2. **Add New Project:** Click **Add New** -> **Project**.
3. **Import Repo:** Find your GitHub repository and click **Import**.
4. **Configure the Project:** 
   - **Important:** Look for the **Root Directory** setting. Click **Edit** and select the `frontend` folder.
   - The Framework Preset should automatically switch to **Vite**.
5. **Add Environment Variables:** Open the "Environment Variables" section and add the URLs you got from Render:
   - `VITE_API_URL`: *Your Backend URL from Render (e.g., `https://ovacare-backend-xxxx.onrender.com`)*
   - `VITE_SOCKET_URL`: *Your Backend URL from Render (e.g., `https://ovacare-backend-xxxx.onrender.com`)*
   - `VITE_ML_API_URL`: *Your ML API URL from Render (e.g., `https://ovacare-ml-api-xxxx.onrender.com`)*
6. **Deploy:** Click the **Deploy** button. Once finished, Vercel will give you a live URL for your frontend (e.g., `https://ovacare-frontend.vercel.app`).

---

## Phase 3: Final Integration (Connecting the Dots)

Now that your frontend is live on Vercel, we need to tell your Render backend to accept connections from it.

1. Go back to your [Render Dashboard](https://dashboard.render.com/).
2. Select your `ovacare-backend` service and go to the **Environment** tab.
3. Find or add the `FRONTEND_URL` variable and set it to your new Vercel URL (e.g., `https://ovacare-frontend.vercel.app`). Do not include a trailing slash `/` at the end of the URL.
4. Click **Save Changes**. This will trigger a quick restart of your backend.

**🎉 Congratulations! Your full-stack OvaCare application is now live on the internet.**
