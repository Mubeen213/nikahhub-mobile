


## Folder structure

nikahhub-mobile/
│
├── app/                          # Expo Router navigation lives here
│   ├── (auth)/                   # Auth flow (grouped routes)
│   │   ├── login.tsx
│   │   ├── signup.tsx
│   │   └── verify-phone.tsx
│   │
│   ├── (main)/                   # Main app flow
│   │   ├── index.tsx             # Home screen
│   │   ├── profile/
│   │   │   └── [id].tsx          # Dynamic profile page
│   │   ├── chat/
│   │   │   └── [chatId].tsx
│   │   └── settings.tsx
│   │
│   ├── _layout.tsx               # Global layout for app
│   └── +not-found.tsx            # 404 screen
│
├── src/                          # Non-navigation business logic
│   ├── components/               # Reusable UI components
│   │   ├── ui/                   # Base UI (Button, Input, Card…)
│   │   ├── forms/                # Form-specific components
│   │   └── common/               # Headers, Avatars, etc.
│   │
│   ├── features/                 # Domain-specific modules
│   │   ├── auth/                 # Auth-specific logic
│   │   │   ├── api.ts            # API calls
│   │   │   ├── hooks.ts          # React Query hooks
│   │   │   └── types.ts          # Types/interfaces
│   │   ├── chat/
│   │   └── profiles/
│   │
│   ├── services/                 # Shared services (API, storage, notifications)
│   │   ├── apiClient.ts          # Axios client
│   │   ├── storage.ts            # AsyncStorage/SecureStore helpers
│   │   ├── notifications.ts      # Push notifications
│   │   └── auth.ts               # Token helpers
│   │
│   ├── hooks/                    # Global reusable hooks (e.g., useTheme, useAuth)
│   ├── utils/                    # Utility functions (validators, formatters, constants)
│   ├── config/                   # App config (env vars, constants)
│   ├── types/                    # Global TypeScript types
│   └── lib/                      # 3rd-party wrappers (e.g., Firebase, Twilio SDK setup)
│
├── assets/                       # Fonts, images, icons, lottie animations
│   ├── fonts/
│   ├── images/
│   └── lottie/
│
├── .env                          # Environment variables
├── app.json / app.config.ts      # Expo config
├── tailwind.config.js            # Tailwind config
└── tsconfig.json                 # TypeScript config
