# Setup

This takes about 20 minutes. Everything uses free services. Do not upgrade any Firebase plan.

## 1. Firebase (BlackBerry Core)

Your project is `blackberry-21f9b`. Open https://console.firebase.google.com and select it.

1. **Authentication > Get started > Sign-in method > Email/Password.** Turn on the first switch and click **Save**.
2. **Firestore Database > Create database.** Choose **Production mode** and the location **northamerica-northeast1**.
3. **Firestore Database > Rules.** Delete the existing rules, paste the contents of `core/firestore.rules`, and click **Publish**.

## 2. GitHub Pages

1. In the repository **BlackBerry**, go to **Settings > Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
3. Wait about a minute. Open https://djames4.github.io/BlackBerry/home/

## 3. First run in BlackBerry Home

1. **Install page:** read it, bookmark the page, then continue.
2. **Connect to BlackBerry Core:** the app checks that Core is reachable and that email sign-in is on. Every check must show a green tick before you can continue. If one fails, the message says how to fix it.
3. **Create your account:** enter an email and a password of at least 6 characters. Use the same details on every device.
4. **Name your home:** finish setup. Your starter rooms and devices are ready.

Setup can be run again from **Settings > Run setup**.

## Troubleshooting

- **"Firebase settings are filled in" fails:** the project ID or key is missing from `home/index.html`.
- **"Email sign-in is turned on" fails:** step 1.1 was not saved.
- **Account creation fails with a permission error:** step 1.3 was not published.
- **Nothing loads on the GitHub address:** wait a few minutes after turning on Pages, then refresh.
