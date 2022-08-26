# Environment Variables

## Vite

Support Vite [Env variables and Modes](https://vitejs.dev/guide/env-and-mode.html#env-files)

| Name  | Value |
| ----- | ----- |
| VITE_DISCORD_GUILD_ID | OpenAir Discord Guild/Server ID |
| VITE_FIREBASE_EMULATOR_AUTH_URI | Firebase Auth Emulator URI <br/> Default value: http://localhost:9099 |
| VITE_FIREBASE_FUNCTIONS_URI | Firebase Cloud Functions Emulator URI <br/> http://localhost:5001/openair-demo/us-central1 |

## Firebase Emulator - Cloud Functions

Support the [Cloud Functions emulator](https://firebase.google.com/docs/functions/config-env#emulator_support)

`functions/.secret.local`

| Name  | Value |
| ----- | ----- |
| DISCORD_CLIENT_ID | Discord Application OAuth CLIENT ID |
| DISCORD_CLIENT_SECRET | Discord Application OAuth CLIENT SECRET |
| DISCORD_REDIRECT | Discord OAuth2 Redirect URL <br/> Default value: http://localhost:5173/auth/callback |
