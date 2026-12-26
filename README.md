# DoseLoom

DoseLoom is a static, browser-based prototype for exploring a prescription workflow and managing a local medication checklist. It is not a medical device or medical service, and it does not provide medical advice.

## Run locally

Open `index.html` in a modern browser, or serve this folder with a static file server:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## What this demo does (and does not do)

- The scanner displays a local image preview and canned sample fields after a short animation. It does not read or analyze uploaded prescriptions. PDF files are not parsed. Files are not sent to an application server.
- The four medicine cards are illustrative sample content, not verified or personalized drug information. Searches filter those cards locally. If available, an optional public NLM RxNorm request checks the entered medicine name for a candidate match; it does not validate or supply the medicine facts displayed in the cards.
- Prescriptions, reminders, and preferences are stored in this browser's `localStorage` for this site's origin. They are not synced to an account or sent to a DoseLoom backend. Browser storage is not encrypted by this app; do not enter sensitive or identifying medical information.
- Reminders are a local checklist and countdown, not a notification service. The app does not schedule browser notifications or send caregiver messages. The notification control only requests browser permission; the chime is played only when manually tested. Snooze and repeat selections are local labels/settings and do not reschedule an alert.
- Tailwind CSS, Three.js, and fonts are loaded from public CDNs; those visual enhancements may need an internet connection.

Always follow the prescription label and consult a licensed clinician or pharmacist about medication decisions.

## Deploy

The GitHub repository can remain private while the static site is publicly served. No application server or prescription-data backend is required.

### Vercel

Import the private `MEDICO-RX` repository into a Vercel project and grant Vercel access to that repository. The included `vercel.json` sets the repository root as the static output directory; no build command or framework is required. Deploy from the project dashboard and use the public URL Vercel returns.

### Render

Create a Static Site from the private `MEDICO-RX` repository and grant Render access to it. Render can use the included `render.yaml` blueprint. It serves the repository root without a build step. Use the public URL Render returns after the service finishes deploying.

The repository does not include credentials or claim a deployment is live. A public website URL exists only after a hosting provider has completed deployment.
