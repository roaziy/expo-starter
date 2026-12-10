# expo-starter

Reusable Expo starter. Clone it, rename, ship.

**Stack:** Expo SDK 58 · Expo Router (file-based) · NativeWind 5 / Tailwind 4 · TypeScript · React Native 0.88

## Use this as a template

```bash
# with history, via GitHub template button or:
gh repo create my-app --template roaziy/expo-starter --clone

# or no history:
npx degit roaziy/expo-starter my-app
```

Then:

```bash
cd my-app
npx expo install   # install deps (SDK-aware)
npx expo start
```

Rename the app in `app.json` (`name`, `slug`, `scheme`) and `package.json` (`name`).

## Scripts

```bash
npx expo start        # dev server
npx expo lint         # lint
npx tsc --noEmit      # typecheck
npx expo-doctor       # diagnose deps/config
npx expo install --fix  # realign deps to the SDK
```

## Structure

- `src/app/` — routes. Every file is a screen; `_layout.tsx` defines navigators. Keep non-route code out.
- `src/components/`, `src/hooks/`, `src/constants/` — everything else.
- `global.css` + `nativewind` — Tailwind classes via `className`.

## Keeping the SDK current

This starter is pinned to **SDK 58**. To bump a clone (or this repo) to the latest:

```bash
npx expo install expo@latest && npx expo install --fix && npx expo-doctor
```

SDK upgrades can carry breaking API changes — run it deliberately, then test. Not automatic by design.

## Docs

- Expo (this SDK): https://docs.expo.dev/versions/v58.0.0/
- Expo Router: https://docs.expo.dev/router/introduction
- NativeWind: https://www.nativewind.dev
