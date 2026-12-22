# MIRZA — iOS app

**Your life. Under control.**

MIRZA stands for **Management · Intelligence · Resources · Zenith · Assistant**.

This is the first Expo / React Native iOS MVP scaffold. It includes a native-feeling five-tab interface for Command, Fitness, Finance, Work and JARVIS, with local prototype state and a savings calculator.

## Run locally

1. Install Node.js LTS and Xcode (for the iOS simulator).
2. From this directory run `npm install`.
3. Run `npx expo start`, then press `i` for the iOS simulator or scan the QR code with Expo Go on an iPhone.

## Current scope

- Fitness: three-day strength plan, core routine, editable weight and protein targets.
- Finance: editable savings balance and target, progress calculation, educational savings tips.
- Work: simple task checklist.
- JARVIS: placeholder conversation UI.

## Banking integration — not enabled yet

The Finance screen deliberately does not collect bank credentials. Live UK account linking requires selecting and onboarding with an authorised Open Banking provider (for example, an appropriate regulated provider such as TrueLayer or Yapily), completing provider security and consent flows, and implementing a secure backend for tokens, refresh, revocation, data minimisation and deletion. No real bank data is accessed by this MVP.

Before public release, add authentication, encrypted server-side storage, privacy and retention controls, consent management, security testing, accessibility, App Store assets and review documentation. Do not describe the prototype as a live banking or financial-advice service.
## UK Open Banking rollout

The Finance screen now shows the requested institution priority: Barclays, Monzo and Revolut first; HSBC, Lloyds and Halifax next; Starling, NatWest and Santander in the expansion wave; then other UK banks where supported. All are labelled planned. This is not live bank coverage. See [OPEN_BANKING_ROLLOUT.md](./OPEN_BANKING_ROLLOUT.md) for the provider due-diligence, secure backend, consent, privacy and release plan.


## Build and install

### Fastest iPhone preview (Expo Go)
1. Install **Expo Go** from the iPhone App Store.
2. On a computer, install Node.js LTS, open this folder, and run `npm install`.
3. Run `npx expo start` and scan the QR code with the iPhone camera / Expo Go.

This runs the native React Native app in Expo Go; it is a preview, not a standalone App Store build.

### Standalone iOS preview
1. Create or sign in to an Expo account.
2. From this folder run `npx eas-cli login`, then `npx eas-cli build:configure` if prompted.
3. Run `npx eas-cli build --platform ios --profile preview`.
4. Follow EAS instructions for Apple signing and device installation. An iOS device build may require Apple Developer credentials and device registration depending on the selected distribution method.

App state (fitness targets, savings figures, completed checklist items and local JARVIS demo messages) is stored on-device using AsyncStorage. This is local prototype storage, not cloud sync or encrypted financial-data storage.
