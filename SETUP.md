# Real Camiguin FC: admin login setup (about 10 minutes, free)

The website is one file: `index.html`. Upload it to any host (Netlify, Vercel, Cloudflare Pages, GitHub Pages, or your own hosting).
Players, officers, members and matches are saved in **Firebase** (Google), free Spark plan, no credit card.

## 1. Create the Firebase project
1. Go to https://console.firebase.google.com and click **Add project** (name it e.g. `real-camiguin-fc`). Google Analytics is not needed.
2. **Build > Firestore Database > Create database**. Choose **Production mode** and a region near you (e.g. `asia-southeast1`).
3. **Build > Authentication > Get started > Sign-in method > Email/Password > Enable > Save**.
4. **Authentication > Settings > User actions**: turn OFF **Enable create (sign-up)** so nobody can register themselves.
5. **Authentication > Users > Add user**: create the admin accounts (email and password) for the officers who will manage the site.

## 2. Add the security rules (important)
1. **Firestore Database > Rules**.
2. Paste everything from `firestore.rules`.
3. Replace `president@example.com`, `secretary@example.com` with the same admin emails from step 1.5. Click **Publish**.

Only those emails can write data or see private details. Everyone else can only read the public pages.

## 3. Connect the website
1. **Project settings (gear icon) > General > Your apps > Web (`</>`)**. Register an app and copy the `firebaseConfig` values.
2. Open `index.html` in a text editor and find `FIREBASE_CONFIG` near the top of the last `<script>`. Replace the `PASTE...` values.
3. Save and upload.

## 4. Allow your domain
**Authentication > Settings > Authorized domains > Add domain**: add your website domain (e.g. `realcamiguinfc.com`). `localhost` and the Firebase domains are already allowed.

## Using it
- Click **Admin** in the top menu and log in. A **Manage** section appears.
- Choose a type: **Player, Officer, Member or Match**, fill in the form, and click **Save**. It shows on the page right away.
- Click **Edit** or **Delete** in the lists below the form. **Club details** sets the club email, SEC no. and TIN.
- Photos are resized automatically in the browser (about 420 px) and saved with the record.
- Until you save your own data, the page shows the sample names.
- Forgot password: use the **Forgot password?** link in the login box.

## Notes
- Address, phone, email and emergency contact are stored in a separate private collection that only admins can read. Guests never receive it.
- Firebase free plan limits (50,000 reads/day, 20,000 writes/day) are far above what a club site needs.
