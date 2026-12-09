# Family Christmas Plan

A five-day schedule for the family visit, December 26–30: meals and outings, with maps. It's a static page hosted on GitHub Pages. The plan itself is saved online in Firebase (Cloud Firestore), so every edit shows up for everyone right away.

- **Viewing:** anyone with the link.
- **Editing:** family members on your editors list, signed in with Google.
- **Maps:** give an event a place (a name or address) and it gets a **Map** button that shows an embedded map plus a link for directions.

## 1. Set up Firebase (about 10 minutes, free tier)

1. Go to <https://console.firebase.google.com>, choose **Create a project** (Analytics isn't needed).
2. **Build → Firestore Database → Create database.** Pick a location near you and start in **production mode**.
3. In Firestore, open the **Rules** tab, paste in the contents of `firestore.rules`, replace the example emails with your family editors' Google emails, and click **Publish**.
4. **Build → Authentication → Get started → Sign-in method → Google → Enable**, then save.
5. **Project settings (gear icon) → General → Your apps → Web (`</>`)**. Register an app (Hosting isn't needed) and copy the `firebaseConfig` values.
6. Open `index.html`, find `FIREBASE_CONFIG` near the bottom, and fill in `apiKey`, `authDomain`, `projectId` and `appId`. These values are meant to be public; the rules from step 3 are what protect the plan.

## 2. Publish on GitHub Pages

1. Create a public repository on GitHub, for example `family-christmas`.
2. Upload `index.html`, `plan.json`, `favicon.svg`, `.nojekyll` and this README to the repository root.
3. **Settings → Pages:** set *Deploy from a branch*, then choose `main` and `/ (root)`.
4. The site goes live at `https://YOUR-USERNAME.github.io/family-christmas/`.
5. Back in Firebase, go to **Authentication → Settings → Authorized domains → Add domain** and add `YOUR-USERNAME.github.io`. Google sign-in won't work on your site until you do this.

## 3. First use

Open the site and click **Sign in to edit** with an editor account. The first time, the starter schedule in `plan.json` is copied into Firebase. From then on, Firebase holds the plan, and `plan.json` is only a fallback.

To add another editor later, add their email to the rules in the Firebase console and publish again.
