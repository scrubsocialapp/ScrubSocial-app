# MedConnect Expo App

This is a fully wired Expo Router app built from the two uploaded MedConnect PDFs, using the uploaded Happy Hours app only as a design/reference benchmark.

## Included
- Onboarding flow
- Nearby professionals home feed
- Traveler detail screen
- Events feed + event details + RSVP toggle
- Community groups + join + posting
- Chat inbox + direct message thread + local send
- Profile/settings + editable profile
- Local assets for logo, avatars, and event/group covers
- AsyncStorage persistence for app state

## Run
```bash
npm install
npx expo start
```

Then open in Expo Go.

## Notes
- State is stored locally on-device with AsyncStorage.
- This version is production-style front-end functionality with mocked local data, designed so a backend can be connected later without redoing the navigation or screen architecture.
