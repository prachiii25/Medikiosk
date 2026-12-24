<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# MediKiosk OPD

MediKiosk supports multilingual outpatient intake, prescription and report scanning, and a doctor desk for reviewing patient submissions.

[Open the original AI Studio project](https://ai.studio/apps/7b7a830b-1883-4b0f-a57e-0fc731ef6407).

## Run locally

Use Node.js 22.12 or later.

```sh
npm install
cp .env.example .env
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Add a Gemini key to `.env` for live AI features. Set a Sarvam key to enable server-side voice playback. The app can fall back to browser speech synthesis when Sarvam is unavailable.

## Verify a local checkout

- Run `npm run lint` to check TypeScript.
- Run `npm run build` to build the client and server.
- Visit `/api/health` on the running server to check that the Express API responds.
- Open **Test Scenarios** in the header to try a sample intake.

## Run a production build locally

```sh
npm run build
npm start
```

The Express server serves the built client and the API on port 3000.
