# Fresh Roast Coach

Static PWA for Vercel.

## Deploy to Vercel
1. Put these files in a GitHub repository.
2. In Vercel, choose **Add New → Project**.
3. Import the repository.
4. Framework preset: **Other**.
5. Leave Build Command empty.
6. Leave Output Directory empty.
7. Deploy.

After deployment, open the Vercel URL in Safari on iPhone.
Use Share → Add to Home Screen for an app-like experience.

The roast timer uses an absolute timestamp, so it catches up correctly after the app has been backgrounded.
iOS does not guarantee audible web alerts while the PWA is suspended.
