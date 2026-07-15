@AGENTS.md

# vocabvault-mobile

React Native mobile app (Expo SDK 57, TypeScript, EAS) for VocabVault — a vocabulary engine.

## Stack

- **Framework:** Expo SDK 57 + expo-router (file-based routing)
- **Language:** TypeScript strict mode (TypeScript 6, React 19)
- **State:** Zustand (`src/store/`)
- **API client:** Axios (`src/services/api.ts`)
- **Package manager:** yarn
- **Builds:** EAS (Expo Application Services)

## Key architecture decision

The mobile app talks **only to the NestJS API** (`vocabvault-backend/apps/api` on port `3000`). Never calls Python services directly.

## Project structure

```
vocabvault-mobile/
├── src/                        # all source code — @/* alias maps here
│   ├── app/                    # expo-router file-based routes
│   ├── components/             # shared UI components
│   ├── constants/theme.ts      # spacing, colors, layout constants
│   ├── hooks/                  # useColorScheme, useTheme
│   ├── screens/                # screen-level components (imported by app/ routes)
│   ├── services/api.ts         # axios client — all API calls go here
│   └── store/index.ts          # zustand global state
├── assets/
├── app.json                    # Expo + EAS config
├── eas.json                    # EAS build profiles
└── .env.example
```

## Path alias

`@/*` → `src/`. Example: `@/services/api`, `@/store`, `@/hooks/use-color-scheme`

## Dev setup

```bash
yarn install
cp .env.example .env
yarn start
```

## Key backend endpoints

- `GET  /health`
- `POST /llm/generate` — vocabulary task (translation, definition, examples, context, quiz)
- `POST /llm/stream` — streaming response (SSE)
- `POST /stt/transcribe` — speech to text
- `POST /ocr/image` — extract text from image
- `POST /ocr/file` — extract text from PDF or Word file
- `POST /vision/identify` — identify object in photo (returns English name to translate)

## Backend API base URL

| Environment | `EXPO_PUBLIC_API_URL` |
|---|---|
| Local dev (simulator) | `http://localhost:3000/api/v1` |
| Local dev (device) | `http://<machine-ip>:3000/api/v1` |
| Production | `https://api.yourdomain.com/api/v1` |

## Conventions

- **No auto-commits.** Always wait for explicit instruction before committing.
- **Package manager:** yarn
- All API calls go through `src/services/api.ts`.
- New routes go in `src/app/`, reusable screen components go in `src/screens/`.
