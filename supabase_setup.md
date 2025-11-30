# Supabase Setup Instructions

To complete the integration, you need to create a Supabase project and get your credentials.

## 1. Create a Supabase Project
1.  Go to [Supabase](https://supabase.com/) and sign in.
2.  Click "New Project".
3.  Choose your organization, name your project (e.g., "Portfolio"), and set a database password.
4.  Select a region close to you.
5.  Click "Create new project".

## 2. Get Credentials
1.  Once your project is created, go to **Project Settings** (gear icon at the bottom of the left sidebar).
2.  Click on **API**.
3.  Find the **Project URL** and copy it.
4.  Find the **anon public** key and copy it.

## 3. Update Code
1.  Open `script.js`.
2.  Replace `'YOUR_SUPABASE_URL'` with your copied Project URL.
3.  Replace `'YOUR_SUPABASE_ANON_KEY'` with your copied anon key.

## 4. Verify
1.  Open `index.html` in your browser.
2.  Open the Developer Tools (F12 or Right-click -> Inspect).
3.  Go to the **Console** tab.
4.  You should see a message: `Supabase initialized: ...` with the Supabase client object.

> [!WARNING]
> Since this is a static site, your API key is visible to anyone who views the source code. This is standard for static sites. Ensure you configure **Row Level Security (RLS)** in your Supabase database to restrict what users can do (e.g., only allow inserting into a contact form table, but not reading or deleting).
