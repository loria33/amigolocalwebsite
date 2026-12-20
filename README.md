# AmigoLocal website

React/TypeScript website for the AmigoLocal iOS and Android app.

## Run and verify

```sh
npm install
npm start
npm test -- --watchAll=false --runInBand
npm run build
node scripts/generate-legal.cjs --check
```

Netlify publishes `build/`. Its SPA fallback supports direct visits to `/privacy`, `/terms`, and `/support`. Assets use absolute paths so nested routes load correctly. Node 22 is configured for the installed React Router version. Jest's module mapping supports React Router's `dom` export with the existing Create React App test runner; Watchman is disabled for portable test runs.

## Store links

The existing iOS link is preserved in `src/App.tsx`. Set `REACT_APP_GOOGLE_PLAY_URL` to the confirmed Google Play listing URL in `.env.local` (see `.env.example`) or the Netlify build environment, then rebuild. Without that setting, the Android button says “Available for Android / Get in touch” and opens a support email; it does not imply that a store link has been verified.

## App policies

Edit `src/legal.json` for both policies. React renders that same content at `/privacy` and `/terms`. `npm run generate:legal` produces standalone HTML that works without JavaScript:

- `/privacy-standalone.html`
- `/eula-standalone.html`

These exact URLs are already referenced by `AmigoLocal/utils/subscriptionConfig.ts`. The build regenerates the documents automatically; `public/legal.css` styles them independently of the marketing site. Netlify serves the real HTML files before its SPA fallback.

## Content sources

Website descriptions were checked against the adjacent app's implementation:

- `App.tsx`, `ThreadsDrawer.tsx`: local chat and saved threads.
- `App.tsx` (`toggleHandsFree`), `components/HandsFreeIntro.tsx`, `hooks/useHandsFree.ts`: hands-free conversation from the top headphones button. The steps on the site follow the app's own intro text.
- `utils/VoiceService.ts`, `dictate.tsx`: speech input and read-aloud behavior. The language model and the voice that reads replies (a bundled DaVoice model) run on the device. Speech recognition does not: `react-native-davoice-tts` 1.0.407 uses Apple's `SFSpeechRecognizer` on iOS without requiring on-device recognition, and the platform `SpeechRecognizer` on Android with a prefer-offline hint. Do not promise that speech-to-text stays on the device or works offline unless that changes.
- `EmailAssistant.tsx`: still in the app, deliberately not marketed. The home page does not mention it; the policies in `src/legal.json` still do, because they describe the app as shipped.
- `NotesScreen.tsx`, `utils/notesStore.ts`: locally saved notes and AI polishing.
- `SpecialAmigo.tsx` and native PDF modules: text and PDF questions. DOCX parsing is a placeholder and is not advertised.
- `constants.ts`: Smarty (1.1 GB), Gema (1.6 GB), TriGema (2.8 GB).
- `utils/freeTierConfig.ts`, `utils/subscriptionConfig.ts`: all three models are free; Premium removes the daily free allowances. Also the seven-day local trial and subscriptions. Prices are deliberately left to store checkout.

All four original September 26, 2026 simulator screenshots in `public/` appear in the gallery. The conversation screenshot is also used in the hero. Existing image files remain available. The hands-free panel is an illustration built in CSS, not a screenshot, and is labelled as one.
