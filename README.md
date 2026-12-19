# Friend AI — GitHub starter

This is a static website starter for Friend AI. It includes a Google sign-in screen wired for Firebase Authentication, plus a simple chat interface placeholder.

## Important: what works now

- Responsive Friend AI interface.
- Google sign-in code is included, but **will not work until you configure Firebase**.
- Chat messages are only displayed in the current page. They are not saved to a cloud account.
- Real AI responses are **not connected yet**. The current response is a placeholder.
- Do not enter private or sensitive information into this prototype.

## Put it on GitHub

1. Create a new repository on GitHub (for example, `friend-ai`).
2. Upload `index.html` and `README.md` to the repository's main branch.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)`, then save.
6. GitHub Pages will provide the website URL after deployment.

## Configure Google sign-in with Firebase

1. Have a parent or guardian help with the Google/Firebase account and project setup.
2. Open the Firebase console: https://console.firebase.google.com/
3. Create a Firebase project for Friend AI.
4. In **Authentication → Sign-in method**, enable **Google**.
5. In **Project settings → General**, register a **Web app** and copy its Firebase configuration.
6. In `index.html`, find `const firebaseConfig = { ... }` and replace:
   - `YOUR_FIREBASE_API_KEY`
   - `YOUR_PROJECT_ID`
   - `YOUR_FIREBASE_APP_ID`
   with the values from Firebase.
7. In Firebase Authentication's authorized domains, add your GitHub Pages domain (for example, `yourusername.github.io`). Also add `localhost` if testing locally.
8. Commit the updated `index.html` to GitHub and wait for Pages to redeploy.

Firebase web configuration is designed to be included in a client app; it is not a private server credential. Configure Firebase Authentication's authorized domains and security settings correctly. Never put an OpenAI API key, service-account private key, or other server secret in this file or a public GitHub repository.

## Next development step

After Google sign-in works, add a secure backend for OpenAI API requests and a database with per-user access rules so each signed-in user can only access their own conversations. Keep all AI provider secret keys on the backend, never in browser JavaScript.
